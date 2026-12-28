---
description: >-
  Use webhooks and the Admin API to keep user roles in sync with your database,
  apply role changes right away, and get alerts when someone gains a sensitive
  role.
---

# React to Role and Group Changes

Authgear sends an [event](non-blocking-events.md#role-and-group-events) to your hooks when [roles and groups](../../admin/user-management/manage-users-roles-and-groups.md) change. This page shows how to use those events for common tasks:

* [Keep user roles in sync with your database](react-to-role-and-group-changes.md#keep-user-roles-in-sync-with-your-database)
* [Apply a role change right away](react-to-role-and-group-changes.md#apply-a-role-change-right-away)
* [Get an alert when someone gains a sensitive role](react-to-role-and-group-changes.md#get-an-alert-when-someone-gains-a-sensitive-role)
* [List everyone who has a role](react-to-role-and-group-changes.md#list-everyone-who-has-a-role)

If you host Authgear yourself, you need release `2026-12-24.0` or later.

## Before you start

A user's **effective roles** are the roles given to the user directly, plus the roles of every group the user is in. They are the roles you see in access tokens and UserInfo, and usually the ones your application needs.

One change can affect the effective roles of many users, and the event does not list them all. This table shows where to find them:

| Event                                     | Users whose effective roles may have changed                           |
| ----------------------------------------- | ---------------------------------------------------------------------- |
| `role.user.added`, `role.user.removed`    | `user_ids` in the payload                                              |
| `group.user.added`, `group.user.removed`  | `user_ids` in the payload                                              |
| `group.role.added`                        | `Role.effectiveUsers` in the Admin API, for each role in the payload   |
| `group.role.removed`                      | Users who have any of the payload's `roles` in your own copy           |
| `role.updated`, when the key changed      | `Role.effectiveUsers` in the Admin API                                 |
| `role.deleted`                            | Users who have the role in your own copy                               |
| `group.deleted`                           | Users who have any of the group's `roles` in your own copy             |
| `group.updated`                           | None. A group's key, name and description do not affect roles          |

After `group.role.removed`, `role.deleted` and `group.deleted`, the Admin API can no longer reliably tell you who was affected, because the link, role or group is gone. If you need to know, keep your own copy of user roles as shown below.

## Keep user roles in sync with your database

Keep a copy of each user's effective roles when you want to join them with your own data, or check them without calling Authgear.

Treat each event as a signal that some users may have changed, then read their current roles from the Admin API. Do not add and remove roles in your copy based on the payload alone: events can arrive in any order, and a user who loses a role directly may still have it through a group.

The following example uses Node.js 18 or later and keeps the copy in memory. Replace `userRoles` with a table in your database.

### Step 1: Set up the project

```sh
npm install express jsonwebtoken
```

Get these values from the Authgear Portal:

* The Admin API private key and key ID, from **Advanced** > **Admin API**. See [Authentication and Security](../../reference/apis/admin-api/authentication-and-security.md).
* The webhook signing key, from **Advanced** > **Hooks** > **Signing Secret**.

### Step 2: Call the Admin API

Create `server.js`. The Admin API identifies objects by [node ID](../../reference/apis/admin-api/using-global-node-ids.md), while events carry plain IDs, so add helpers to convert between them.

```javascript
const crypto = require("node:crypto");
const fs = require("node:fs");
const express = require("express");
const jwt = require("jsonwebtoken");

const PROJECT_ID = process.env.AUTHGEAR_PROJECT_ID; // e.g. "myapp"
const ENDPOINT = process.env.AUTHGEAR_ENDPOINT; // e.g. "https://myapp.authgear.cloud"
const KEY_ID = process.env.AUTHGEAR_ADMIN_API_KEY_ID;
const PRIVATE_KEY = fs.readFileSync(process.env.AUTHGEAR_ADMIN_API_KEY_FILE);
const WEBHOOK_SECRET = process.env.AUTHGEAR_WEBHOOK_SECRET;

async function adminAPI(query, variables) {
  const token = jwt.sign({}, PRIVATE_KEY, {
    algorithm: "RS256",
    audience: PROJECT_ID,
    expiresIn: "5m",
    keyid: KEY_ID,
  });
  const response = await fetch(`${ENDPOINT}/_api/admin/graphql`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${token}`,
    },
    body: JSON.stringify({ query, variables }),
  });
  if (!response.ok) {
    throw new Error(`Admin API returned HTTP ${response.status}`);
  }
  const { data, errors } = await response.json();
  if (errors) {
    throw new Error(`Admin API error: ${JSON.stringify(errors)}`);
  }
  return data;
}

function toNodeID(type, id) {
  return Buffer.from(`${type}:${id}`).toString("base64url");
}

function fromNodeID(nodeID) {
  return Buffer.from(nodeID, "base64url").toString().split(":")[1];
}
```

### Step 3: Refresh users' roles

`refreshUsers` replaces the copy of each given user with their current effective roles. Running it twice, or late, still gives the right result.

```javascript
// Your copy: user ID -> [{ id, key }]. Use a database table in production.
const userRoles = new Map();

const USERS_WITH_ROLES = `
  query ($ids: [ID!]!) {
    nodes(ids: $ids) {
      ... on User {
        id
        effectiveRoles { edges { node { id key } } }
      }
    }
  }
`;

async function refreshUsers(userIDs) {
  const uniqueIDs = [...new Set(userIDs)];
  for (let i = 0; i < uniqueIDs.length; i += 100) {
    const batch = uniqueIDs.slice(i, i + 100);
    const { nodes } = await adminAPI(USERS_WITH_ROLES, {
      ids: batch.map((id) => toNodeID("User", id)),
    });
    batch.forEach((userID, index) => {
      const user = nodes[index];
      if (user == null) {
        userRoles.delete(userID); // The user was deleted.
        return;
      }
      userRoles.set(
        userID,
        user.effectiveRoles.edges.map(({ node }) => ({
          id: fromNodeID(node.id),
          key: node.key,
        }))
      );
    });
  }
}
```

### Step 4: Find the affected users

`affectedUserIDs` follows the table in [Before you start](react-to-role-and-group-changes.md#before-you-start). It also handles `user.created`, `user.deleted` and `user.anonymized`, so that the copy follows users as they come and go.

```javascript
const ROLE_EFFECTIVE_USERS = `
  query ($id: ID!, $after: String) {
    node(id: $id) {
      ... on Role {
        list: effectiveUsers(first: 100, after: $after) {
          edges { node { id } }
          pageInfo { hasNextPage endCursor }
        }
      }
    }
  }
`;

// Reads every page of a list and returns the plain IDs in it.
async function listIDs(query, variables) {
  const ids = [];
  let after = null;
  do {
    const data = await adminAPI(query, { ...variables, after });
    const list = data.node ? data.node.list : data.list;
    if (list == null) {
      break; // The role no longer exists.
    }
    ids.push(...list.edges.map(({ node }) => fromNodeID(node.id)));
    after = list.pageInfo.hasNextPage ? list.pageInfo.endCursor : null;
  } while (after);
  return ids;
}

function usersInCopyWithAnyRole(roles) {
  const roleIDs = new Set(roles.map((role) => role.id));
  return [...userRoles.entries()]
    .filter(([, current]) => current.some((role) => roleIDs.has(role.id)))
    .map(([userID]) => userID);
}

async function affectedUserIDs({ type, payload }) {
  switch (type) {
    case "role.user.added":
    case "role.user.removed":
    case "group.user.added":
    case "group.user.removed":
      return payload.user_ids;
    case "group.role.added": {
      const userIDs = [];
      for (const role of payload.roles) {
        const id = toNodeID("Role", role.id);
        userIDs.push(...(await listIDs(ROLE_EFFECTIVE_USERS, { id })));
      }
      return userIDs;
    }
    case "role.updated":
      if (payload.old_role.key === payload.new_role.key) {
        return [];
      }
      return listIDs(ROLE_EFFECTIVE_USERS, {
        id: toNodeID("Role", payload.new_role.id),
      });
    case "role.deleted":
      return usersInCopyWithAnyRole([payload.role]);
    case "group.role.removed":
    case "group.deleted":
      return usersInCopyWithAnyRole(payload.roles);
    case "user.created":
    case "user.deleted":
    case "user.anonymized":
      return [payload.user.id];
    default:
      return []; // Ignore other events.
  }
}
```

### Step 5: Receive the events

Verify the [signature](webhooks.md#verifying-signature), respond, then do the work. Handle one event at a time, so that an older read of a user cannot overwrite a newer one. Authgear does not resend an event you have accepted, so retry the work yourself when the Admin API fails.

```javascript
const RETRY_DELAYS = [1, 5, 30, 120]; // Seconds to wait before each retry.

async function withRetries(job) {
  for (let attempt = 0; ; attempt++) {
    try {
      return await job();
    } catch (error) {
      if (attempt === RETRY_DELAYS.length) {
        throw error;
      }
      await new Promise((resolve) =>
        setTimeout(resolve, RETRY_DELAYS[attempt] * 1000)
      );
    }
  }
}

let queue = Promise.resolve();

function enqueue(job) {
  queue = queue
    .then(() => withRetries(job))
    .catch((error) => console.error(error));
  return queue;
}

function isValidSignature(body, signature) {
  const expected = crypto
    .createHmac("sha256", WEBHOOK_SECRET)
    .update(body)
    .digest("hex");
  const a = Buffer.from(expected);
  const b = Buffer.from(signature ?? "");
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}

const app = express();

app.post(
  "/authgear-webhook",
  express.raw({ type: "application/json", limit: "1mb" }),
  (req, res) => {
    if (!isValidSignature(req.body, req.get("x-authgear-body-signature"))) {
      res.sendStatus(401);
      return;
    }
    const event = JSON.parse(req.body);
    enqueue(async () => refreshUsers(await affectedUserIDs(event)));
    res.sendStatus(200);
  }
);

app.listen(process.env.PORT ?? 9999);
```

The queue in this example lives in memory, and one process handles all events. In production, use a durable job queue that keeps jobs across restarts, retries failed ones, and handles one job at a time.

### Step 6: Add the webhook in the portal

1. In the Authgear Portal, go to **Advanced** > **Hooks**.
2. In **Non-Blocking Events**, add a webhook with the URL of your server, such as `https://example.com/authgear-webhook`.
3. Click **Save**.

The webhook receives every non-blocking event. The `default` case in `affectedUserIDs` ignores the ones this example does not need.

### Step 7: Rebuild the copy on a schedule

Your copy can miss a change:

* Authgear does not resend a non-blocking event when delivery fails, for example while your server is down.
* [Some changes](non-blocking-events.md#role-and-group-events), such as user imports, send no role or group event.
* Your server accepts an event but does not finish the work, for example because it restarts, or the Admin API still fails after the last retry.

Run `rebuild` once to fill the copy for the first time, then on a schedule, such as every night. It refreshes every user who has a role now, and every user already in your copy.

```javascript
const ALL_ROLES = `
  query ($after: String) {
    list: roles(first: 100, after: $after) {
      edges { node { id } }
      pageInfo { hasNextPage endCursor }
    }
  }
`;

async function rebuild() {
  const userIDs = [...userRoles.keys()];
  for (const roleID of await listIDs(ALL_ROLES, {})) {
    const id = toNodeID("Role", roleID);
    userIDs.push(...(await listIDs(ROLE_EFFECTIVE_USERS, { id })));
  }
  await refreshUsers(userIDs);
}

enqueue(rebuild);
setInterval(() => enqueue(rebuild), 24 * 60 * 60 * 1000);
```

## Apply a role change right away

An access token keeps the roles it was issued with until it expires, which is 30 minutes after it is issued by default. If your API reads roles from the token, a user who loses a role can keep using it until then. Refreshing the token may not help at once: new tokens and UserInfo can still show the old roles for up to 5 minutes after the change.

For actions where that delay matters, such as issuing a refund, use the token only to identify the user, and check the role in [your own copy](react-to-role-and-group-changes.md#keep-user-roles-in-sync-with-your-database):

```javascript
// userID is the `sub` claim of an access token you have already verified.
function hasRole(userID, roleKey) {
  const roles = userRoles.get(userID) ?? [];
  return roles.some((role) => role.key === roleKey);
}
```

Your copy is updated a moment after the change. If you cannot accept even that, or a missed event, query `User.effectiveRoles` in the Admin API at the time of the action.

## Get an alert when someone gains a sensitive role

This [TypeScript hook](denohooks.md) posts a message to Slack when a role you watch is given to a user or a group, or when a user joins a group you watch.

1. Create an [incoming webhook](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/) in Slack and copy its URL.
2. In the Authgear Portal, go to **Advanced** > **Hooks** and add a hook in the **Non-blocking Events** tab.
3. Select **TypeScript**, click **Edit**, and paste the script below.
4. Set the three constants at the top, then click **Save**.

```typescript
const SLACK_WEBHOOK_URL = "https://hooks.slack.com/services/REPLACE_ME";
const WATCHED_ROLES = ["admin"];
// The event does not say which roles a group has,
// so list the groups that give the roles above.
const WATCHED_GROUPS = ["managers"];

interface Item {
  key: string;
}

interface RoleGroupEvent {
  type: string;
  payload: { roles?: Item[]; groups?: Item[]; user_ids?: string[] };
}

function keys(items: Item[] = []): string[] {
  return items.map((item) => item.key);
}

function makeMessage(e: RoleGroupEvent): string | null {
  const roles = keys(e.payload.roles).filter((k) => WATCHED_ROLES.includes(k));
  const groups = keys(e.payload.groups);
  const users = e.payload.user_ids ?? [];

  switch (e.type) {
    case "role.user.added":
      if (roles.length === 0 || users.length === 0) return null;
      return `Role ${roles.join(", ")} was given to user ${users.join(", ")}`;
    case "group.role.added":
      if (roles.length === 0 || groups.length === 0) return null;
      return `Role ${roles.join(", ")} was given to group ${groups.join(", ")}`;
    case "group.user.added": {
      const watched = groups.filter((k) => WATCHED_GROUPS.includes(k));
      if (watched.length === 0 || users.length === 0) return null;
      return `User ${users.join(", ")} joined group ${watched.join(", ")}`;
    }
    default:
      return null;
  }
}

export default async function (e: RoleGroupEvent): Promise<void> {
  const text = makeMessage(e);
  if (text == null) return;
  await fetch(SLACK_WEBHOOK_URL, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ text }),
  });
}
```

You may get an alert for a role the user already had, because the event lists everything the request named.

The alert can also miss a user who gains the role:

* When you are alerted that a watched role was given to a group, add that group to `WATCHED_GROUPS`. Otherwise, you get no alert for users who join it later.
* [Some changes](non-blocking-events.md#role-and-group-events), such as user imports, send no role or group event.
* Authgear does not resend an event when delivery fails.

To catch what the alert misses, [list everyone who has the role](react-to-role-and-group-changes.md#list-everyone-who-has-a-role) on a schedule and compare the result with the previous one.

## List everyone who has a role

Use `Role.effectiveUsers` in the Admin API for an access review, or to check who a role change will affect before you make it. It includes users who have the role only through a group, which `Role.users` leaves out.

```graphql
query {
  roles(first: 10, searchKeyword: "department_lead") {
    edges {
      node {
        key
        effectiveUsers(first: 100) {
          edges {
            node {
              id
              standardAttributes
              groups {
                edges {
                  node {
                    key
                  }
                }
              }
            }
          }
          pageInfo {
            hasNextPage
            endCursor
          }
        }
      }
    }
  }
}
```

`searchKeyword` can match more than one role, so check `key` in the result. See [Role.effectiveUsers](../../reference/apis/admin-api/api-queries-and-mutations.md#id-1.10-role.effectiveusers) for how to read more than 100 users.

## Related

* [Non-blocking Events](non-blocking-events.md#role-and-group-events)
* [Webhooks](webhooks.md)
* [Manage Users Roles and Groups](../../admin/user-management/manage-users-roles-and-groups.md)
