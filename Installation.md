# 1. Create namespace for Pipelines

`kubectl create namespace pipelines`

# 2. Create secret for internal database

Create an env file with three keys: `postgresql-password`, `postgresql-postgres-password` and `postgresql-replication-password`. These are passwords for a custom user, superuser and replication user for internal PostgreSQL database. Please choose a hard and different passwords for these.

The file should look like this:

<pre><code>postgresql-password=<b>&lt;password&gt;</b>
postgresql-postgres-password=<b>&lt;password&gt;</b>
postgresql-replication-password=<b>&lt;password&gt;</b></pre></code>

Then create a secret called `splink-pipelines-database` from this file:

<pre><code>kubectl create secret generic -n pipelines database-local-info --from-env-file=<b>&lt;env-file-location&gt;</b></pre></code>

# 3. Reserve a global external ip address in gcp

Create an external ip address called `splink-pipelines` in gcloud SDK:

`gcloud compute addresses create splink-pipelines --global --ip-version IPV4`

# 4. Configure a domain to point to the reserved ip address

This can be done with any domain provider. An `A record` must be configured, and not a CNAME.

# 5. Set up a consent screen for GCP login

This can be done at [https://console.cloud.google.com/apis/credentials/consent](https://console.cloud.google.com/apis/credentials/consent)

For more information check [https://cloud.google.com/iap/docs/enabling-kubernetes-howto#oauth-configure](https://cloud.google.com/iap/docs/enabling-kubernetes-howto#oauth-configure)

# 6. Create an IAP oauth credential

Create an `OAuth client ID` at [https://console.cloud.google.com/apis/credentials](https://console.cloud.google.com/apis/credentials). Set Application type as `Web application`. Name can be anything.

Set an authorized redirect URI to <pre><code>https://iap.googleapis.com/v1/oauth/clientIds/<b>&lt;CLIENT_ID&gt;</b>:handleRedirect</code></pre>

Download the corresponding JSON.

Remember for `client id` and `client secret`

# 7. Create a secret with IAP oauth credentials.

Create an env file with two keys: `client_id` and `client_secret`. These should have the same values as int the previous step `client id` and `client secret` respectively.

The file should look like this:

<pre><code>client_id=<b>&lt;iap-client-id&gt;</b>
client_secret=<b>&lt;iap-client-secret&gt;</b></pre></code>

Then create a secret called `pipelines-iap-client-id` from this file:

<pre><code>kubectl create secret generic -n pipelines pipelines-iap-client-id --from-env-file=<b>&lt;env-file-location&gt;</b></pre></code>