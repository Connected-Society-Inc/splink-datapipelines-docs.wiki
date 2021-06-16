# Access to Pipelines

## Credentials

To give access to Pipelines, users need to get permissions to it. It can be done at [https://console.cloud.google.com/security/iap](https://console.cloud.google.com/security/iap) selecting the backend service in `pipelines` namespace. By default its name is `pipelines/splink-poc-ingress-nginx-controller`.

After selection, new users or groups can be added by clicking on **Add member** button. The role which needs to be given is under `Cloud IAP`, and it's called `IAP-Secured Web App User`.

> By default users can get access only from the project's domain. This can be changed by setting the Oauth Consent Screen to `External`. This can be done at [https://console.cloud.google.com/apis/credentials/consent](https://console.cloud.google.com/apis/credentials/consent). However, this will initiate a review process of Google. It can take even several days!

## Web based client

Pipelines site will be accessible on the domain chosen during installation. It can be accessed by users which got the necessary permission described in the previous chapter.

## Command line based client

CLI needs 2 files to be in the current working directory: `cli-client-secret.json` and `iap-client-secret.json`. These should be generated during installation.

`SPLINK_PATH` environmental variable needs to be also set. This should be the domain address where Pipelines can be accessed. This is the same domain which were used during installation.

Necessary Python modules can be installed by issuing `pip install -r requirements.txt` at the folder of the CLI.

When these are met, then the two CLI command are:

`python -m milestonedataservice`

`python -m orchestrationengine`