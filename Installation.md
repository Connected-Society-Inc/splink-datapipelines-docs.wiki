# 1. Create namespace for Pipelines

`kubectl create namespace pipelines`

# 2. Create secret for internal database

Create an env file with three keys: `postgresql-password`, `postgresql-postgres-password` and `postgresql-replication-password`. These are passwords for a custom user, superuser and replication user for internal PostgreSQL database. Please choose a hard and different passwords for these.

The file should look like this:

<pre><code>postgresql-password=<b>&lt;password&gt;</b>
postgresql-postgres-password=<b>&lt;password&gt;</b>
postgresql-replication-password=<b>&lt;password&gt;</b></code></pre>

Then create a secret called `splink-pipelines-database` from this file:

<pre><code>kubectl create secret generic -n pipelines database-local-info --from-env-file=<b>&lt;env-file-location&gt;</b></code></pre>

# 3. Reserve a global external ip address in gcp

Create an external ip address called `splink-pipelines` in gcloud SDK:

`gcloud compute addresses create splink-pipelines --global --ip-version IPV4`

# 4. Configure a domain to point to the reserved ip address

This can be done with any domain provider. An `A record` must be configured, and not a CNAME.

# 5. Set up a consent screen for GCP login

Check if there is already a consent screen configured:

`gcloud alpha iap oauth-brands list`

If not, then create one:

<pre><code>gcloud alpha iap oauth-brands create --application_title="Splink pipelines" --support_email=<b>&lt;support-email&gt;</b></code></pre>

`<support-email>` will be shown for contact when somebody tries to login when they don't have access.

The created (or already existing) brand has a `name`. This will be needed later.

For more information check [https://cloud.google.com/iap/docs/programmatic-oauth-clients#configuring_consent_screen](https://cloud.google.com/iap/docs/programmatic-oauth-clients#configuring_consent_screen)

# 6. Create an IAP oauth credential

To create an Oauth client ID issue the following command:

<pre><code>gcloud alpha iap oauth-clients create <b>&lt;brand-name&gt;</b> --display_name=<b>&lt;<client-display-name>&gt;</b></code></pre>

`<brand-name>` is the name of the brand from the previous step. `<client-display-name>` can be anything which describes this client properly, e.g. `iap-client-id`.

Remember name and secret from the output of the previous command. <b>Name and display name are two different properties!</b>

Replace `<oauth-client-name>` with the name in this small this small script, and run it:

<pre><code>oauth_name=<b>&lt;<oauth-client-name>&gt;</b>
client_id=$(echo "$oauth_name" | sed 's/^.*\/identityAwareProxyClients\/\([^\/]\+\)$/\1/')
echo "{\"web\":{\"client_id\":\"$client_id\"}}" > iap-client-secret.json
echo "client id: $client_id"
</code></pre>

This script will create an `iap-client-secret.json` file, which is needed for cli later. Remember client id from the output.

# 7. Create a secret with IAP oauth credentials.

Create an env file with two keys: `client_id` and `client_secret`. These should have the same values as int the previous step `client id` and `secret` respectively.

The file should look like this:

<pre><code>client_id=<b>&lt;iap-client-id&gt;</b>
client_secret=<b>&lt;iap-client-secret&gt;</b></pre></code>

Then create a secret called `pipelines-iap-client-id` from this file:

<pre><code>kubectl create secret generic -n pipelines pipelines-iap-client-id --from-env-file=<b>&lt;env-file-location&gt;</b></pre></code>

# 8. Create a service account for GCS access

Create a service account at [https://console.cloud.google.com/iam-admin/serviceaccounts](https://console.cloud.google.com/iam-admin/serviceaccounts).