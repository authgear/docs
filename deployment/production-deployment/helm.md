---
description: >-
  Deploy Authgear on Kubernetes with the official Helm charts: requirements,
  provisioning the cluster and services, installing, upgrading and
  troubleshooting.
---

# Deploy with Helm chart

[authgear/helm-charts](https://github.com/authgear/helm-charts) is the recommended way to deploy Authgear on Kubernetes.

{% hint style="info" %}
Don't want to run and upgrade Authgear yourself? We can run a private deployment for you in the region you choose. See [how a vendor-run private cloud compares with managed Keycloak hosting](https://www.authgear.com/post/managed-keycloak-vs-private-cloud/).
{% endhint %}

### Requirements

This section includes information about the software and the hardware requirements to run Authgear on Kubernetes.

#### Kubernetes requirements

The minimum supported version of Kubernetes is 1.23.

Here is a list of used Kubernetes features and their earliest available version.
- [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) is available since v1.21
- [Pod Disruption Budget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) is available since v1.21
- [autoscaling/v2](https://kubernetes.io/docs/reference/using-api/deprecation-guide/#horizontalpodautoscaler-v126) is available since v1.23

#### Storage requirements

Authgear does not store persist data on disk. It stores data in a PostgreSQL instance and a Redis instance.

Authgear allows the end-user to upload their profile image. This feature is disabled by default. If you enable it, then Authgear requires an object store. The supported object store are AWS S3, GCP GCS, and Azure Blob Storage.

#### CPU requirements

2CPUs is recommended for the basic setup.

#### Memory requirements

4GB memory is recommended for the basic setup.

#### Database requirements

PostgreSQL is the only supported database. PostgreSQL greater than or equal to 16 is recommended.

The extension `pg_partman` must be installed. The version of `pg_partman` depends on your PostgreSQL version.

The database must have at least 5GB storage. The exact amount of storage depend on the number of users. About 100MB of storage is required to store 10,000 users.

By default, Authgear uses the `public` schema.

Authgear has 3 separate connection URLs to PostgreSQL
- Database URL to the database that stores main data.
- Audit database URL to the database that stores audit logs.
- Search database URL to the database that stores search data. (Only if you do not use ElasticSearch)

Do not make changes to the PostgreSQL databases, the schemas, the tables, the columns, or the rows.

#### Redis requirements

Authgear stores user sessions and other ephemeral data in Redis. The requirement is roughly 30kB per user. The recommended version of Redis is >= 6.2.

#### Elasticsearch requirements

Authgear portal provides the search feature with Elasticsearch or PostgresSQL. If you decided to use Elasticsearch, a minimal setup of Elasticsearch consists of 3 Elasticsearch nodes is required. Each node requires 1 Core of CPU and 2GB of memory.

{% hint style="info" %}
For projects expecting more than 10,000 users, ElasticSearch is recommended for optimal search performance. In addition, when using PostgreSQL search, the result will not include a total count of matching items.
{% endhint %}

#### Web browser requirements

Authgear specifies the supported web browsers with browserslist.

[Here](https://github.com/authgear/authgear-server/blob/main/authui/.browserslistrc) is the link to the browserslist.

To visualize the browserslist, please visit [https://browsersl.ist/](https://browsersl.ist/) and paste the browserslist into it.

#### Hardware requirements summary

* CPU: 2 Cores CPU for the k8s nodes; 3 Cores for Elasticsearch
* Memory: 4GB memory for the k8s nodes; 6GB memory for Elasticsearch
* PostgreSQL 16 with compatible version of `pg_partman`, at least 5GB storage.
* Redis >= 6.2, with 30kB per user. 10000 users require 300MB.

### How to install this Helm chart

This section provides detailed steps on how to install this Helm chart.

#### Preparation on your local machine

You need to install the following tools on your local machine.

* `kubectl` with a version matching the Kubernetes server version. For example, if the server is 1.23, then you should be using the latest version of `kubectl` 1.23.x.
* Helm v3. You should use the latest version.
* Docker daemon. You need to be able to run Docker container on your local machine. If Docker daemon is unavailable, you need to download the binary release of Authgear to proceed. See Download binary release for details.

#### Pick an image tag

You need to pick an image tag that is suitable for deployment.

You should pick an image tag which is in form of `YYYY-MM-dd.digit`, for example, `2025-11-26.0`.

For the rest of the guide, `TAG` refers to the tag you have picked.

#### Download binary release

> This step is optional if your local machine has a running Docker daemon.

If for some reason your local machine cannot have Docker daemon running, you can download the binary release of Authgear.

* Visit [https://github.com/authgear/authgear-server/releases](https://github.com/authgear/authgear-server/releases) to download the binary.
* You should choose a release closest to your intended version of Authgear.
* Currently, the binary is built for linux amd64 only.
* The name of the binary is in the format `authgear-lite-<platform>-<arch>-TAG` and `authgear-portal-lite-<platform>-<arch>-TAG`.
* You need to download both.

The following guide assumes you have downloaded the binary to your working directory and renamed them to `./authgear` and `./authgear-portal` respectively.

#### Obtain a domain name

You need to obtain a domain name from an Internet domain registrar. If you already have a domain name, you can skip this step.

#### Overview of the subdomains

This Helm chart assumes you have an apex domain dedicated to Authgear. Assume your apex domain is `myapp.com`.

Here is the list of subdomain assignments.

```
Authgear App ID  Domain                        Description
accounts         accounts.myapp.com            The default endpoint of the app "accounts"
accounts         accounts.portal.myapp.com     The custom domain endpoint of the app "accounts"
                 portal.myapp.com              The Authgear portal endpoint
app1             app1.myapp.com                The default endpoint of the app "app1"
...
...
```

#### Provision the Kubernetes cluster

If you have a Kubernetes cluster already, you can skip creating a new one. Otherwise, follow the instructions from your cloud provider to create a new one. Refer to the Hardware requirements summary to configure the node pool.

#### Provision the PostgreSQL database instance

> It is strongly recommended that you set up an external production-ready PostgreSQL instance.

If you have a PostgreSQL database instance already, you can skip creating a new one. Otherwise, follow the instructions from your cloud provider to create a new one. Refer to the Database requirements to configure the instance.

Create 2 or 3 PostgreSQL databases within the instance. Create 1 PostgreSQL user for each PostgreSQL database. Make sure the PostgreSQL user has full access to the PostgreSQL database. See Database requirements for details.

#### Provision the Redis instance

> It is strongly recommended that you set up an external production-ready Redis instance.

If you have a Redis instance already, you can skip creating a new one. Otherwise, follow the instructions from your cloud provider to create a new one. Refer to the Redis requirements to configure the instance.

You should reserve 1 Redis database for Authgear.

#### Provision the cloud object store

> This step is optional if you do not enable profile image.

Follow the corresponding guide of supported cloud object stores to create and configure.

For S3, Authgear needs the region, bucket name, access key ID and secret access key.

For GCS, Authgear needs the bucket name, service account and the credential JSON file.

For Azure Blob Storage, Authgear needs the storage account, container and access key.

It is recommended that you configure the object store to be non-public.

#### Provision the SMTP server

If you have a SMTP server already, you can skip this step. Otherwise, you can subscribe to services such as SendGrid.

#### Provision the NGINX ingress controller

If the Kubernetes cluster has NGINX ingress controller set up already, you can skip this step. Otherwise, you can use the Helm chart from [NGINX ingress controller](https://kubernetes.github.io/ingress-nginx/).

Note that Authgear expects the source IP of the incoming request to be correct. The source IP is used in rate limiting. If the source IP is incorrect, all requests are considered as coming the same source IP, making the limit being reached very soon.

One way correct the source IP is to set `externalTrafficPolicy` to `Local`. The caveat of this approach is that if the request is routed to a node without any NGINX ingress controller running on, the request is dropped. The simplest way to ensure one NGINX ingress controller running on a node is to use [DaemonSet](https://github.com/kubernetes/ingress-nginx/blob/helm-chart-4.0.17/charts/ingress-nginx/values.yaml#L191).

You need to change your DNS record so that all traffic of your domain go to the Kubernetes cluster.

#### Provision the cert-manager

[cert-manager](https://cert-manager.io/docs/) automates the process of obtaining, renewing and using TLS certificates issued by [Let's Encrypt](https://letsencrypt.org/).

If you decide to manage TLS certificates by yourself, you can skip this step. Otherwise, you can use the Helm chart from [cert-manager](https://cert-manager.io/docs/installation/helm/)

Note that it is recommended that [you install the CRDs independent of the Helm chart](https://cert-manager.io/docs/installation/helm/#option-1-installing-crds-with-kubectl). The advantage of this approach is that the CRD resources can stay intact even if you uninstall the Helm chart.

#### Create 2 namespaces

It is recommended to create these 2 namespaces.

* `authgear`: Install the helm chart in this namespace
* `authgear-apps`: Authgear-generated resources are in this namespace.

```
$ kubectl create namespace authgear
$ kubectl create namespace authgear-apps
```

#### Create your own Helm chart

You need to create a few Kubernetes resources to support the Authgear Helm chart. So the best way is to create your own Helm chart and make the Authgear Helm chart a dependency.

**Create the Helm chart**

Create your Helm chart and then remove the generated boilerplate `.yaml` in the `templates/` directory.

```
$ helm create authgear-deploy
$ cd authgear-deploy/templates
$ rm -rf tests/ NOTES.txt deployment.yaml hpa.yaml httproute.yaml ingress.yaml service.yaml serviceaccount.yaml
$ cd -
```

**Add Authgear as dependency**

Open `Chart.yaml` with your editor and make the following changes. The latest version can be found [here](https://github.com/authgear/helm-charts/releases).

```diff
--- a/authgear-deploy/Chart.yaml
+++ b/authgear-deploy/Chart.yaml
@@ -3,3 +3,7 @@ name: authgear-deploy
 type: application
 version: 0.1.0
 appVersion: 0.1.0
+dependencies:
+- name: authgear
+  version: "USE_LATEST_VERSION_HERE"
+  repository: "https://authgear.github.io/helm-charts"
```

Run the following to download dependencies.

```
$ helm dependency update ./authgear-deploy
```

**Create cert-manager HTTP01 issuer and DNS01 issuer**

You need to create a [HTTP01 issuer](https://cert-manager.io/docs/configuration/acme/http01/) and a [DNS01 issuer](https://cert-manager.io/docs/configuration/acme/dns01/) in both namespaces. So there are 4 issuers you need to create in total.

**Run database migration**

{% tabs %}
{% tab title="Docker" %}
```
$ docker run --rm -it quay.io/theauthgear/authgear-server:TAG authgear database migrate up \
  --database-url DATABASE_URL \
  --database-schema public
$ docker run --rm -it quay.io/theauthgear/authgear-server:TAG authgear images database migrate up \
  --database-url DATABASE_URL \
  --database-schema public
$ docker run --rm -it quay.io/theauthgear/authgear-server:TAG authgear audit database migrate up \
  --database-url AUDIT_DATABASE_URL \
  --database-schema public
$ docker run --rm -it quay.io/theauthgear/authgear-portal:TAG authgear-portal database migrate up \
  --database-url DATABASE_URL \
  --database-schema public

# Run this if you are using postgresql as search service
$ docker run --rm -it quay.io/theauthgear/authgear-server:TAG authgear search database migrate up \
  --search-database-url SEARCH_DATABASE_URL \
  --search-database-schema public
```
{% endtab %}

{% tab title="Binary" %}
```
$ ./authgear database migrate up \
  --database-url DATABASE_URL \
  --database-schema public
$ ./authgear images database migrate up \
  --database-url DATABASE_URL \
  --database-schema public
$ ./authgear audit database migrate up \
  --database-url AUDIT_DATABASE_URL \
  --database-schema public
$ ./authgear-portal database migrate up \
  --database-url DATABASE_URL \
  --database-schema public
  
# Run this if you are using postgresql as search service
$ ./authgear search database migrate up \
  --search-database-url SEARCH_DATABASE_URL \
  --search-database-schema public
```
{% endtab %}
{% endtabs %}

**Create Elasticsearch index**

> This step is optional if you do not enable Elasticsearch.

{% tabs %}
{% tab title="Docker" %}
```
$ docker run --rm -it quay.io/theauthgear/authgear-server:TAG authgear internal elasticsearch create-index \
  --elasticsearch-url ELASTICSEARCH_URL
```
{% endtab %}

{% tab title="Binary" %}
```
$ ./authgear internal elasticsearch create-index \
  --elasticsearch-url ELASTICSEARCH_URL
```
{% endtab %}
{% endtabs %}

**Create the "accounts" app**

Create the following directory structure

```
$ mkdir -p resources/authgear
```

Generate the `authgear.yaml` and `authgear.secrets.yaml`. Save the files to `resources/authgear` folder.

{% tabs %}
{% tab title="Docker" %}
```
$ docker run -v "$PWD"/resources:/app/resources --rm -it quay.io/theauthgear/authgear-server:TAG authgear init \
  --output-folder=resources/authgear \
  --for-helm-chart
```
{% endtab %}

{% tab title="Binary" %}
```
$ ./authgear init \
  --output-folder=resources/authgear \
  --for-helm-chart
```
{% endtab %}
{% endtabs %}

Run the command in an interactive terminal. Without a TTY, `authgear init` skips the prompts and writes the default values. Answer the prompts as follows and accept the default for the rest:

| Prompt                                              | Answer                                                                          |
| --------------------------------------------------- | ------------------------------------------------------------------------------- |
| App ID                                              | `accounts`                                                                      |
| HTTP origin of authgear                             | `https://accounts.portal.myapp.com`                                             |
| Turn off email verification                         | `false`                                                                         |
| SMTP host, port, username, password, sender address | Leave empty. SMTP is configured in the Helm chart values.                       |
| Select a service for searching                      | `postgresql` if you use PostgreSQL search. The default is `elasticsearch`.      |
| HTTP origin of portal                               | `https://portal.myapp.com`                                                      |

With `--for-helm-chart`, the generated `authgear.secrets.yaml` contains only keys. Database, Redis and SMTP credentials come from the Helm chart values.

Create the "accounts" app, its default domain `accounts.myapp.com` and its custom domain `accounts.portal.myapp.com`

{% tabs %}
{% tab title="Docker" %}
```
$ docker run -v "$PWD"/resources:/app/resources --rm -it quay.io/theauthgear/authgear-portal:TAG authgear-portal internal configsource create ./resources/authgear \
  --database-url DATABASE_URL \
  --database-schema public
$ docker run --rm -it quay.io/theauthgear/authgear-portal:TAG authgear-portal internal domain create-default accounts \
  --database-url DATABASE_URL \
  --database-schema public \
  --default-domain-suffix ".myapp.com"
$ docker run --rm -it quay.io/theauthgear/authgear-portal:TAG authgear-portal internal domain create-custom accounts \
  --database-url DATABASE_URL \
  --database-schema public \
  --apex-domain myapp.com \
  --domain accounts.portal.myapp.com
```
{% endtab %}

{% tab title="Binary" %}
```
$ ./authgear-portal internal configsource create ./resources/authgear \
  --database-url DATABASE_URL \
  --database-schema public
$ ./authgear-portal internal domain create-default accounts \
  --database-url DATABASE_URL \
  --database-schema public \
  --default-domain-suffix ".myapp.com"
$ ./authgear-portal internal domain create-custom accounts \
  --database-url DATABASE_URL \
  --database-schema public \
  --apex-domain myapp.com \
  --domain accounts.portal.myapp.com
```
{% endtab %}
{% endtabs %}

**Prepare the values.yaml**

Refer to Helm chart values reference and prepare the `./authgear-deploy/values.yaml`.

Remember to provide the correct client ID. The client ID can be found in the generated `authgear.yaml`.

A few values are easy to miss:

* Set `authgear.defaultDomain` to your apex domain, and also list it in `authgear.allDefaultDomains`. Only `allDefaultDomains` creates the wildcard Ingress for `*.myapp.com`; without it, `accounts.myapp.com` and the default domain of every app return 404.
* Set `authgear.deno.image`. The Deno server is always deployed.
* If you use PostgreSQL search, set `authgear.postgresqlsearch.enabled` to `true` with the search database URL and schema. Otherwise user search fails.
* Set `authgear.portalServer.adminAPI.endpoint` to the admin Service the chart creates: `http://RELEASE_NAME-admin.NAMESPACE.svc.cluster.local`, for example `http://authgear-deploy-admin.authgear.svc.cluster.local`.

```yaml
authgear:
  authgear:
    defaultDomain: "myapp.com"
    allDefaultDomains:
    - domain: "myapp.com"
      ingress:
        enabled: true
        tls:
          enabled: true
      certManager:
        enabled: true
      secretName: "tls-star-myapp-com"
    deno:
      image: "quay.io/theauthgear/authgear-deno:DENO_TAG"
    postgresqlsearch:
      enabled: true
      databaseURL: "SEARCH_DATABASE_URL"
      databaseSchema: "public"
    portalServer:
      adminAPI:
        endpoint: "http://authgear-deploy-admin.authgear.svc.cluster.local"
```

**Create deployment-specific authgear.secrets.yaml**

Create a Secret that contains a `authgear.secrets.yaml` shared by all apps.

For example,

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: authgear-vendor-resources
type: Opaque
data:
  authgear.secrets.yaml: |-
    {{ include "authgear.authgearSecretsYAML" .Values.authgear | b64enc }}
```

In your `./authgear-deploy/values.yaml`, use this Secret.

```yaml
# This `authgear` field means override the values of the subchart `authegar`.
authgear:
  # This `authgear` field is part of the structure of the values of Authgear helm chart.
  # As you can see at https://github.com/authgear/helm-charts/blob/authgear-10.26.1/authgear/values.yaml#L1
  # the values are all rooted at `authgear`.
  authgear:
    appCustomResources:
      path: "/var/resources/authgear"
      volume:
        secret:
          secretName: authgear-vendor-resources
          items:
          - key: authgear.secrets.yaml
            path: authgear.secrets.yaml
```

**Install your Helm chart**

Install your helm chart with

```
helm install authgear-deploy ./authgear-deploy --namespace authgear --values ./authgear-deploy/values.yaml
```

**Create the first portal admin**

The portal has no users after installation. Create a user in the "accounts" app with the Admin API, from the admin server pod:

```
$ kubectl exec --namespace authgear deploy/authgear-deploy-admin -- \
  authgear internal admin-api invoke \
  --app-id accounts \
  --endpoint http://127.0.0.1:3002 \
  --host accounts.myapp.com \
  --query 'mutation createUser($email: String!, $password: String!) { createUser(input: { definition: { loginID: { key: "email", value: $email } }, password: $password }) { user { id } } }' \
  --variables-json '{"email":"EMAIL","password":"PASSWORD"}'
```

The response contains the node ID of the user. Decode it to get the raw user ID:

```
$ python3 -c 'import base64,sys; s=sys.argv[1]; print(base64.urlsafe_b64decode(s+"="*(-len(s)%4)).decode().split(":",1)[1])' NODE_ID
```

Then make the user an owner of the "accounts" app. The portal pod has two containers, so name the portal server container:

```
$ kubectl exec --namespace authgear deploy/authgear-deploy-portal -c authgear-portal-server -- \
  authgear-portal internal collaborator add \
  --app-id accounts \
  --user-id RAW_USER_ID \
  --role owner
```

You can now sign in to `https://portal.myapp.com` with that email and password.

### How to upgrade Authgear

If there are no breaking changes that require migration to be performed between the running version and the target version, an upgrade is as simple as setting `authgear.mainServer.image` and `authgear.portalServer.image` to a newer value.

If there are breaking changes, migration usually will be provided as a subcommand.

New features usually require database migration to add new tables and new columns. You may need to run database migration before you run `helm upgrade`. We try hard to make sure the modification to the database is backward-compatible, which means older version of Authgear can run with a higher version of database schema.

### Helm chart values reference

Please refer to [https://github.com/authgear/helm-charts/blob/master/authgear/values.yaml](https://github.com/authgear/helm-charts/blob/master/authgear/values.yaml)

| Name                                                                | Type    | Required | Description                                                                                                                                                                                                                 |
| ------------------------------------------------------------------- | ------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `authgear.appNamespace`                                             | String  | No       | The namespace to store Kubernetes resources created by Authgear. It is recommended to create a new namespace instead of reusing an existing one. You must create this namespace in advance. The default is `authgear-apps`. |
| `authgear.databaseURL`                                              | String  | Yes      | The database URL for Authgear to store its main data                                                                                                                                                                        |
| `authgear.databaseSchema`                                           | String  | Yes      | The database schema for Authgear to store its main data                                                                                                                                                                     |
| `authgear.redisURL`                                                 | String  | Yes      | The Redis URL for Authgear to store data with expiration, such as user sessions.                                                                                                                                            |
| `authgear.logLevel`                                                 | String  | No       | The log level                                                                                                                                                                                                               |
| `authgear.sentryDSN`                                                | String  | No       | The sentry DSN to report error logs                                                                                                                                                                                         |
| `authgear.ingress.enabled`                                          | Boolean | No       | Whether to create Ingresses according to the convention of this Helm chart                                                                                                                                                  |
| `authgear.ingress.class`                                            | String  | No       | The Ingress class. Only NGINX ingress controller is supported. The default is `nginx`                                                                                                                                       |
| `authgear.certManager.enabled`                                      | Boolean | No       | Whether cert-manager was installed by you and is available for this Helm chart to use. The default is `true`                                                                                                                |
| `authgear.certManager.issuer.dns01.name`                            | String  | Depends  | The name of the DNS01 issuer. It is required when cert-manager is enabled                                                                                                                                                   |
| `authgear.certManager.issuer.dns01.kind`                            | String  | Depends  | The kind of the DNS01 issuer. The default is `Issuer`                                                                                                                                                                       |
| `authgear.certManager.issuer.dns01.group`                           | String  | Depends  | The group of the DNS01 issuer. The default is `cert-manager.io`                                                                                                                                                             |
| `authgear.certManager.issuer.http01.name`                           | String  | Depends  | The name of the HTTP01 issuer. It is required when cert-manager is enabled                                                                                                                                                  |
| `authgear.certManager.issuer.http01.kind`                           | String  | Depends  | The kind of the HTTP01 issuer. The default is `Issuer`                                                                                                                                                                      |
| `authgear.certManager.issuer.http01.group`                          | String  | Depends  | The group of the HTTP01 issuer. The default is `cert-manager.io`                                                                                                                                                            |
| `authgear.defaultDomain`                                            | String  | Yes      | The apex domain you assign to Authgear, for example `myapp.com`. The portal is served at `portal.myapp.com`.                                                                                                                |
| `authgear.allDefaultDomains`                                        | List    | Yes      | Wildcard domains for app endpoints. Include `defaultDomain` here: each entry creates the `*.domain` Ingress (with `ingress`, `certManager` and `secretName` for its TLS certificate).                                       |
| `authgear.tls.portal.secretName`                                    | String  | No       | The name of the Secret to store the portal TLS certificate `portal.defaultDomain`                                                                                                                                           |
| `authgear.tls.portalAuthgear.secretName`                            | String  | No       | The name of the Secret to store the portal Authgear TLS certificate, for the host in `portalServer.authgear.endpoint`                                                                                                       |
| `authgear.smtp.host`                                                | String  | Yes      | The SMTP host                                                                                                                                                                                                               |
| `authgear.smtp.port`                                                | Integer | No       | The SMTP port. The default is `587`                                                                                                                                                                                         |
| `authgear.smtp.mode`                                                | String  | No       | The SMTP mode. Valid values are `normal` and `ssl`. When mode is `normal`, SSL usage is inferred from the port.                                                                                                             |
| `authgear.smtp.username`                                            | String  | No       | The SMTP username                                                                                                                                                                                                           |
| `authgear.smtp.password`                                            | String  | No       | The SMTP password                                                                                                                                                                                                           |
| `authgear.elasticsearch.enabled`                                    | Boolean | No       | Whether elasticsearch was deployed by you separately and is available for Authgear to use. The default is `false`                                                                                                           |
| `authgear.elasticsearch.url`                                        | String  | Depends  | The URL to the elasticsearch                                                                                                                                                                                                |
| `authgear.postgresqlsearch.enabled`                                 | Boolean | No       | Whether to use PostgreSQL for search. The default is `false`                                                                                                                                                                |
| `authgear.postgresqlsearch.databaseURL`                             | String  | Depends  | The database URL for the search data. It is required when PostgreSQL search is enabled                                                                                                                                      |
| `authgear.postgresqlsearch.databaseSchema`                          | String  | Depends  | The database schema for the search data. It is required when PostgreSQL search is enabled                                                                                                                                   |
| `authgear.twilio.accountSID`                                        | String  | Depends  | The account SID of your Twilio subscription. It is required if you allow your users to authenticate with SMS. Either one of Twilio or Nexmo is enough                                                                       |
| `authgear.twilio.authToken`                                         | String  | Depends  | The auth token SID of your Twilio subscription.                                                                                                                                                                             |
| `authgear.nexmo.apiKey`                                             | String  | Depends  | The API key of your Nexmo subscription. It is required if you allow your users to authenticate with SMS. Either one of Twilio or Nexmo is enough                                                                            |
| `authgear.nexmo.apiSecret`                                          | String  | Depends  | The API secret of your Nexmo subscription.                                                                                                                                                                                  |
| `authgear.auditLog.enabled`                                         | Boolean | No       | Whether to make audit log available to view on the portal                                                                                                                                                                   |
| `authgear.auditLog.cronjob.enabled`                                 | Boolean | No       | Whether to enable the cronjob to run `pg_partman` procedure to create partitions                                                                                                                                            |
| `authgear.auditLog.cronjob.schedule`                                | String  | No       | The cron expression                                                                                                                                                                                                         |
| `authgear.auditLog.databaseURL`                                     | String  | Yes      | The database URL for Authgear to store its log data                                                                                                                                                                         |
| `authgear.auditLog.databaseSchema`                                  | String  | Yes      | The database schema for Authgear to store its log data                                                                                                                                                                      |
| `authgear.analytic.enabled`                                         | Boolean | No       | Whether to collect analytic data. The default is `false`                                                                                                                                                                    |
| `authgear.analytic.redisURL`                                        | String  | Depends  | The Redis URL for Authgear to store analytic data. It is required when `analytic.enabled` is `true`                                                                                                                         |
| `authgear.mainServer.image`                                         | String  | Yes      | The Authgear server image                                                                                                                                                                                                   |
| `authgear.mainServer.resources`                                     | Object  | No       | Kubernetes ResourceRequirements for the main server                                                                                                                                                                         |
| `authgear.adminServer.resources`                                    | Object  | No       | Kubernetes ResourceRequirements for the admin API server                                                                                                                                                                    |
| `authgear.resolverServer.resources`                                 | Object  | No       | Kubernetes ResourceRequirements for the resolver server                                                                                                                                                                     |
| `authgear.background.resources`                                     | Object  | No       | Kubernetes ResourceRequirements for the background daemon                                                                                                                                                                   |
| `authgear.deno.image`                                               | String  | Yes      | The Deno server image, for example `quay.io/theauthgear/authgear-deno:TAG`. Deno runs hooks and is always deployed                                                                                                          |
| `authgear.imagesServer.cdn.host`                                    | String  | No       | The CDN host for serving images                                                                                                                                                                                             |
| `authgear.imagesServer.objectStore.type`                            | String  | No       | The object store type. Valid values are `GCP_GCS`, `AWS_S3`, `AZURE_BLOB_STORAGE`, `ALIBABA_CLOUD_OSS` and `MINIO` (any S3-compatible endpoint).                                                                            |
| `authgear.imagesServer.objectStore.awsS3.region`                    | String  | No       | The S3 region                                                                                                                                                                                                               |
| `authgear.imagesServer.objectStore.awsS3.bucketName`                | String  | No       | The S3 bucket name                                                                                                                                                                                                          |
| `authgear.imagesServer.objectStore.awsS3.accessKeyID`               | String  | No       | The S3 access key ID                                                                                                                                                                                                        |
| `authgear.imagesServer.objectStore.awsS3.secretAccessKey`           | String  | No       | The S3 secret access key                                                                                                                                                                                                    |
| `authgear.imagesServer.objectStore.gcpGCS.bucketName`               | String  | No       | The GCS bucket name                                                                                                                                                                                                         |
| `authgear.imagesServer.objectStore.gcpGCS.serviceAccount`           | String  | No       | The GCS service account. Typically in form of an email address.                                                                                                                                                             |
| `authgear.imagesServer.objectStore.gcpGCS.credentialsJSONContent`   | String  | No       | The content of the GCS credential JSON.                                                                                                                                                                                     |
| `authgear.imagesServer.objectStore.azureBlobStorage.storageAccount` | String  | No       | The name of the storage account                                                                                                                                                                                             |
| `authgear.imagesServer.objectStore.azureBlobStorage.container`      | String  | No       | The name of the container                                                                                                                                                                                                   |
| `authgear.imagesServer.objectStore.azureBlobStorage.accessKey`      | String  | No       | The access key                                                                                                                                                                                                              |
| `authgear.portalServerProxy.image`                                  | String  | No       | The Nginx sidecar image                                                                                                                                                                                                     |
| `authgear.portalServer.image`                                       | String  | Yes      | The Authgear portal server image                                                                                                                                                                                            |
| `authgear.portalServer.email.sender`                                | String  | No       | The email header Sender                                                                                                                                                                                                     |
| `authgear.portalServer.email.replyTo`                               | String  | No       | The email header Reply-To                                                                                                                                                                                                   |
| `authgear.portalServer.authgear.appID`                              | String  | Yes      | The app ID of the Authgear providing authentication for the portal server                                                                                                                                                   |
| `authgear.portalServer.authgear.clientID`                           | String  | Yes      | The client ID for the portal server to use Authgear                                                                                                                                                                         |
| `authgear.portalServer.authgear.endpoint`                           | String  | Yes      | The endpoint of the Authgear used by the portal server                                                                                                                                                                      |
| `authgear.portalServer.adminAPI.endpoint`                           | String  | Yes      | The endpoint of the admin API server: `http://RELEASE_NAME-admin.NAMESPACE.svc.cluster.local`, the admin Service created by this chart.                                                                                     |
| `authgear.portalServer.resources`                                   | Object  | No       | Kubernetes ResourceRequirements for the portal server                                                                                                                                                                       |
| `authgear.appCustomResources.path`                                  | String  | No       | The custom resources directory applied to every app. It provides global theming for this particular deployment.                                                                                                             |
| `authgear.appCustomResources.volume`                                | Object  | No       | Kubernetes Volume without the name field                                                                                                                                                                                    |
| `authgear.portalCustomResources.path`                               | String  | No       | The custom resources directory applied to the portal server. It provides theming for this particular deployment.                                                                                                            |
| `authgear.portalCustomResources.volume`                             | Object  | No       | Kubernetes Volume without the name field                                                                                                                                                                                    |

### Troubleshooting

#### Duplicate Ingress definition

When you upgrade the Helm chart from v5 to v6, the Ingress admission controller will complain about duplicate Ingress definition. To resolve this problem, you have to manually delete the existing Ingress resources first. So the upgrade has downtime.

### Appendices

#### Customize the subdomain assignment

This Helm chart has its own convention on the subdomain assignment and CANNOT be customized. If you want to customize the assignment, you can set `authgear.ingress.enabled` to `false`. You can then study the source code of this Helm chart, and create the Ingresses to suit your needs.
