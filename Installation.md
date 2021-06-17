# 1. Download Pipelines artifacts

Download `splink-pipelines-cli-<version>.tar.gz`, `pipelines-images-<version>.tar.gz`, and `splink-pipelines-<version>.tgz` files from the given GCS bucket. Store them in a folder, and set the working directory to that folder.

# 2. Create namespace for Pipelines

<pre><code>kubectl create namespace pipelines
kubectl create namespace argo-workflows</code></pre>

# 3. Create secret for internal database

Create an env file with three keys: `postgresql-password`, `postgresql-postgres-password` and `postgresql-replication-password`. These are passwords for a custom user, superuser and replication user for internal PostgreSQL database. Please choose a hard and different passwords for these.

The file should look like this:

<pre><code>postgresql-password=<b>&lt;password&gt;</b>
postgresql-postgres-password=<b>&lt;password&gt;</b>
postgresql-replication-password=<b>&lt;password&gt;</b></code></pre>

Then create a secret called `splink-pipelines-database` from this file:

<pre><code>kubectl create secret generic -n pipelines splink-pipelines-database --from-env-file=<b>&lt;env-file-location&gt;</b></code></pre>

# 4. Reserve a global external ip address in gcp

Create an external ip address called `splink-pipelines` in gcloud SDK:

<pre><code>gcloud compute addresses create splink-pipelines --global --ip-version IPV4</code></pre>

# 5. Configure a domain to point to the reserved ip address

This can be done with any domain provider. An `A record` must be configured, and not a CNAME. The domain name will be needed for installation with Helm.

# 6. Set up a consent screen for GCP login

Check if there is already a consent screen configured:

<pre><code>gcloud alpha iap oauth-brands list</code></pre>

If not, then create one:

<pre><code>gcloud alpha iap oauth-brands create --application_title="Splink pipelines" --support_email=<b>&lt;support-email&gt;</b></code></pre>

`<support-email>` will be shown for contact when somebody tries to login when they don't have access.

The created (or already existing) brand has a `name`. This will be needed later.

For more information check [https://cloud.google.com/iap/docs/programmatic-oauth-clients#configuring_consent_screen](https://cloud.google.com/iap/docs/programmatic-oauth-clients#configuring_consent_screen)

# 7. Create an IAP oauth credential

To create an Oauth client ID issue the following command:

<pre><code>gcloud alpha iap oauth-clients create <b>&lt;brand-name&gt;</b> --display_name=<b>&lt;client-display-name&gt;</b></code></pre>

`<brand-name>` is the name of the brand from the previous step. `<client-display-name>` can be anything which describes this client properly, e.g. `iap-client-id`.

Remember name and secret from the output of the previous command. <b>Name and display name are two different properties!</b>

Replace `<oauth-client-name>` with the name in this small this small script, and run it:

<pre><code>oauth_name=<b>&lt;oauth-client-name&gt;</b>
client_id=$(echo "$oauth_name" | sed 's/^.*\/identityAwareProxyClients\/\([^\/]\+\)$/\1/')
echo "{\"web\":{\"client_id\":\"$client_id\"}}" > iap-client-secret.json
echo "client id: $client_id"
</code></pre>

This script will create an `iap-client-secret.json` file, which is needed for cli later. Remember client id from the output.

# 8. Create a secret with IAP oauth credentials.

Create an env file with two keys: `client_id` and `client_secret`. These should have the same values as int the previous step `client id` and `secret` respectively.

The file should look like this:

<pre><code>client_id=<b>&lt;iap-client-id&gt;</b>
client_secret=<b>&lt;iap-client-secret&gt;</b></pre></code>

Then create a secret called `pipelines-iap-client-id` from this file:

<pre><code>kubectl create secret generic -n pipelines pipelines-iap-client-id --from-env-file=<b>&lt;env-file-location&gt;</b></pre></code>

# 9. Create a service account for GCS access

Create a service account with:

<pre><code>gcloud alpha iam service-accounts create pipelines-gcs-sa --description="GCS access account for pipelines" --display-name="Pipelines GCS account"</code></pre>

Set the necessary roles:

<pre><code>gcloud beta projects add-iam-policy-binding <b>&lt;project-id&gt;</b> --member=serviceAccount:pipelines-gcs-sa@<b>&lt;project-id&gt;</b>.iam.gserviceaccount.com --role=roles/storage.admin</code></pre>

Where `<project-id>` is the id of the whole Google Cloud project where the used cluster is.

# 10. Create secret for GCS access

Create a key for service account of GCS access:

<pre><code>gcloud iam service-accounts keys create pipelines-gcs-credentials.json --iam-account=pipelines-gcs-sa@<b>&lt;project-id&gt;</b>.iam.gserviceaccount.com</code></pre>

A key file will be downloaded to `pipelines-gcs-credentials.json`

Create a secret from the key file:

<pre><code>kubectl create secret generic -n argo-workflows pipelines-gcs-credentials --from-file=serviceAccountKey=pipelines-gcs-credentials.json
kubectl create secret generic -n pipelines pipelines-gcs-credentials --from-file=serviceAccountKey=pipelines-gcs-credentials.json</code></pre>

`pipelines-gcs-credentials.json` file can be deleted after this.

# 11. Create secret for Github access

First, an SSH key must be generated for a Github account which has the necessary credentials:

<pre><code>ssh-keygen -t rsa -b 4096 -C "&lt;github-account-email-address&gt;"</code></pre>

**Do not set a passphrase!**

Add the generated key to Github according to [https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

Then create a secret with the created key:

<pre><code>kubectl create secret generic -n argo-workflows github-key --from-file=id_rsa=&lt;private-ssh-key&gt;</code></pre>

> Private key is usually the one which doesn't have an extension!

# 12. Upload images to a container registry

There are four options currently:

* gcr.io
* asia.gcr.io
* eu.gcr.io
* us.gcr.io

Load images from the gzipped image tarball.

<pre><code>docker load -i pipelines-images-<b>&ltversion>&gt;</b>.tar.gz</code></pre>

Make sure that it's possible to push images to Google Cloud registry. Authentication can be configured according to [https://cloud.google.com/container-registry/docs/advanced-authentication#gcloud-helper](https://cloud.google.com/container-registry/docs/advanced-authentication#gcloud-helper):

<pre><code>gcloud auth login
gcloud auth configure-docker</code></pre>

Then tag and push images it according to the chosen option and the project id used for the cluster:

<pre><code>CONTAINER_REGISTRY=<b>&lt;container-registry&gt;</b>
PROJECT_ID=<b>&lt;project-id&gt;</b>
docker images | awk '{ print $1 }' | grep -e '^pipelines-' | sed -e "s/^\(.*\)$/docker tag \\1:latest $CONTAINER_REGISTRY\\/$PROJECT_ID\\/\\1:latest; docker push $CONTAINER_REGISTRY\\/$PROJECT_ID\\/\\1:latest/" | xargs -d\\n -L 1 bash -c</pre></code>

# 13. Install Pipelines with Helm

Replace `<container-registry>`, `<project-id>` and `<domain>` with the proper values, and issue this Helm command:

<pre><code>helm install splink-pipelines splink-pipelines-<b>&lt;version&gt;</b>.tgz --namespace pipelines --set global.registry.url=<b>&lt;container-registry&gt;</b> --set imageCredentials.repoPath=<b>&lt;project-id&gt;</b> --set domain=<b>&lt;domain&gt;</b></code></pre>

> A managed certificate will be created for the given domain. This can take even 1 hour! Pipelines won't be accessible until then. The certificate's status can be checked with `kubectl describe ManagedCertificate -n pipelines splink-poc-managed-cert`

# 14. Create an OAuth Client ID for CLI access

Go to Google Cloud's Credentials page at [https://console.cloud.google.com/apis/credentials](https://console.cloud.google.com/apis/credentials). Create a new Oauth Client ID credential. Set **Application type** to `Desktop app`. Set **name** to `splink-pipelines-cli`. Click **OK** on the popup, then download the credential's JSON by clicking the download button int line of the created credential. Save it, rename it to `cli-client-secret.json` and move to the working directory.

# 15. Extract package of CLI

Extract `splink-pipelines-cli-<version>.tar.gz` to the working directory with:

<pre><code>tar -xzf splink-pipelines-cli-<b>&lt;version&gt;</b>.tar.gz</code></pre>