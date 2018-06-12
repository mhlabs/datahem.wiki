# 1. Create a project and enable billing
Skip this step if you already have a suitable project linked to a billing account.

1. [Create a project](https://cloud.google.com/resource-manager/docs/creating-managing-projects#creating_a_project) to host your datahem solution.

2. [Enable billing for your project](https://cloud.google.com/billing/docs/how-to/modify-project#enable_billing_for_a_project) 

Notice that all steps below that requires execution of git, gcloud, mvn or making changes of code can be done through [Google Cloud Shell](https://cloud.google.com/shell/docs/quickstart) (tools are already installed) and [Google Cloud Shell Editor](https://console.cloud.google.com/cloudshell/editor).

# 2. Deploy the Collector on Java App Engine Standard and Cloud Endpoints

1. Be careful when selecting the region since you can't change it later. Run:

```shell
gcloud app create \
--project=$PROJECT_ID \
--region=$REGION
```

2. Clone the collector repository and change directory to the cloned folder

```shell
git clone https://github.com/mhlabs/datahem.collector.git
cd datahem.collector
```

3. Generate open-api, configure cloud endpoints and deploy the collector by running: 
```shell
mvn endpoints-framework:openApiDocs -Dendpoints.project.id=$PROJECT_ID 
gcloud endpoints services deploy target/openapi-docs/openapi.json 
mvn appengine:deploy -Dendpoints.project.id=$PROJECT_ID
```

4. Check that it is up and running and responding with a 200 or 204 by executing a curl.

```shell
curl 'https://$PROJECT_ID.appspot.com/collect/$STREAM_ID/' --data-binary 'test' -i
```

# 3. Tracker

Instructions to implement tracker using Google Tag Manager. The datahem tracker supports multiple GA trackers and collector endpoints (if you want to send data to separate test and prod environments).

1. Sign in to [Google Tag Manager](https://tagmanager.google.com/?hl=en#/home) and enter the correct container.

2. Create a new User Defined Variable of type custom javascript and name it "GA CustomTask" and copy/paste code from [customtask.js](https://github.com/mhlabs/datahem.tracker/blob/master/src/main/js/org/datahem/measurement_protocol/customtask.js)

3. Create a new User Defined Variable of type constant and name it "datahem collector endpoints" and assign it the value of one or more collector servlet URLs (comma separated) that you have configured in the collector section above. Replace <PROJECT ID TEST> and <PROJECT ID PROD> with your project ID/IDs.

```shell
https://<PROJECT ID TEST>.appspot.com/collect/,https://<PROJECT ID PROD>.appspot.com/collect/
```

4. Edit your User Defined Variable [GA Settings (explained by Simo Ahava)](https://www.simoahava.com/analytics/google-analytics-settings-variable-in-gtm/) by adding an entry in "Fields to set", name it "customTask" and give it the value "{{GA CustomTask}}" to reference the User Defined Variable created in step 2 above.

5. Enter the Google Tag Manager Preview Mode, visit your site and open the console in your browser by pressing Ctrl+Shift+J (Google Chrome on Windows / Linux). Select the "Network" tab, filter on "collect", reload the webpage and you should se a request sent to Google and to your own endpoint/endpoints. Make sure you receive a status 200 or 204 on your requests, that means your collector has received the request and responded to it. If not, make sure the request is sent to the URL used by your collector.

# 4. Set up the environment with Infrastructor
1. [Enable Google Deployment Manager on your project](https://console.cloud.google.com/flows/enableapi?apiid=deploymentmanager) from [enable from console.](https://console.cloud.google.com/flows/enableapi?apiid=deploymentmanager) or running the following command:

```shell
gcloud services enable deploymentmanager.googleapis.com
```

2. Clone the datahem.infrastructor repository, change directory, run command to enable necessary api:s and setup cloud storage bucket for dataflow files

```shell
git clone https://github.com/mhlabs/datahem.infrastructor.git
cd datahem.infrastructor/python
gcloud deployment-manager deployments create setup-apis --config setup-apis.yaml
gcloud deployment-manager deployments create setup-processor --config setup-processor-resources.yaml
```

3. Setup necessary dataset and pubsub topics and subscriptions for each of the data sources you want to add by running command below (replace ua-1234567-89 and UA-1234567-89 with your lower case alphanumeric GA TRACKING ID)

```shell
gcloud deployment-manager deployments create ga-property-ua123456789 --template add-streaming-source.py --properties streamId:ua123456789
```
Check that operation completed successfully and you have the following resources listed in the console:
```shell
NAME                                         TYPE                    STATE      ERRORS  INTENT
bigquery-dataset-UA-1234567-89-entities      bigquery.v2.dataset     COMPLETED  []
pubsub-subscription-UA-1234567-89-backup     pubsub.v1.subscription  COMPLETED  []
pubsub-subscription-UA-1234567-89-processor  pubsub.v1.subscription  COMPLETED  []
pubsub-topic-UA-1234567-89                   pubsub.v1.topic         COMPLETED  []
pubsub-topic-UA-1234567-89-entities          pubsub.v1.topic         COMPLETED  []
```

(4). You can double check that dataset and topics and subscriptions are created by going to [Google BigQuery](https://console.cloud.google.com/bigquery) and check that you have a dataset named with your GA TRACKING ID (but without dashes) and [Pub/Sub topics and subscriptions](https://console.cloud.google.com/cloudpubsub) according to below.

```shell
#topics
projects/<PROJECT ID>/topics/<GA TRACKING ID>
projects/<PROJECT ID>/topics/<GA TRACKING ID>-entities

#subscriptions
projects/<PROJECT ID>/subscriptions/<GA TRACKING ID>-backup
projects/<PROJECT ID>/subscriptions/<GA TRACKING ID>-processor
```

(5). Create views for the GA table

```shell
gcloud deployment-manager deployments create bigquery-test-view --template create-bigquery-view-template.py --properties streamId:$STREAM_ID
```

Which should result in:

```shell
NAME                                           TYPE               STATE      ERRORS  INTENT
bigquery-dataset-ua123456789-view-event        bigquery.v2.table  COMPLETED  []
bigquery-dataset-ua123456789-view-exception    bigquery.v2.table  COMPLETED  []
bigquery-dataset-ua123456789-view-impression   bigquery.v2.table  COMPLETED  []
bigquery-dataset-ua123456789-view-pageview     bigquery.v2.table  COMPLETED  []
bigquery-dataset-ua123456789-view-product      bigquery.v2.table  COMPLETED  []
bigquery-dataset-ua123456789-view-promotion    bigquery.v2.table  COMPLETED  []
bigquery-dataset-ua123456789-view-search       bigquery.v2.table  COMPLETED  []
bigquery-dataset-ua123456789-view-social       bigquery.v2.table  COMPLETED  []
bigquery-dataset-ua123456789-view-timing       bigquery.v2.table  COMPLETED  []
bigquery-dataset-ua123456789-view-traffic      bigquery.v2.table  COMPLETED  []
bigquery-dataset-ua123456789-view-transaction  bigquery.v2.table  COMPLETED  []
```

# 5. Processor

1. Clone the datahem.processor repository

```shell
git clone https://github.com/mhlabs/datahem.processor.git
cd datahem.processor
```
2. You can either compile and execute a processing job directly or compile and create a template and then execute the template.
    1. [Process Google Analytics Data (Measurement Protocol)](https://github.com/mhlabs/datahem.processor/blob/master/src/main/java/org/datahem/processor/measurementprotocol/README.md)
    2. [Stream data to backup](https://github.com/mhlabs/datahem.processor/blob/master/src/main/java/org/datahem/processor/pubsub/backup/README.md)

