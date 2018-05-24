# 1. General
Skip the first 2 steps if you already have a suitable project linked to a billing account.

1. [Create a project](https://cloud.google.com/resource-manager/docs/creating-managing-projects#creating_a_project) to host your datahem solution.

2. [Enable billing for your project](https://cloud.google.com/billing/docs/how-to/modify-project#enable_billing_for_a_project) 

Notice that all steps below that requires execution of git, gcloud, mvn or making changes of code can be done through [Google Cloud Shell](https://cloud.google.com/shell/docs/quickstart) (tools are already installed) and [Google Cloud Shell Editor](https://console.cloud.google.com/cloudshell/editor).

# 2. Collector

1. Follow the ["Before you begin" section in "Quickstart for Java 8 for App Engine Standard Environment"](https://cloud.google.com/appengine/docs/standard/java/quickstart#before-you-begin). Be careful when selecting the region since you can't change it later.

or run:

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

3. Edit your [datahem.collector/src/main/webapp/web.xml](https://github.com/mhlabs/datahem.collector/blob/master/src/main/webapp/WEB-INF/web.xml) to use your Google Analytics tracking id ([Find your Google Analytics tracking ID](https://support.google.com/analytics/answer/1008080?hl=en)).

```xml
  <servlet>
    <servlet-name>MeasurementProtocolServlet</servlet-name>
    <servlet-class>org.datahem.collector.CollectorServlet</servlet-class>
    <init-param>
            <param-name>pubSubTopicId</param-name>
            <param-value>ua123456789</param-value><!-- change this value to your lower case and alpha numeric GA TRACKING ID! -->
    </init-param>
  </servlet>
  
  <!-- one servlet-mapping per source -->
  <servlet-mapping>
    <servlet-name>MeasurementProtocolServlet</servlet-name>
    <url-pattern>/collect/UA-1234567-89/</url-pattern><!-- change this value to your lower case and alpha numeric GA TRACKING ID! -->
  </servlet-mapping>
```

4. Deploy the collector. Make sure you are in the datahem.collector folder that contains the [pom.xml](https://github.com/mhlabs/datahem.collector/blob/master/pom.xml) file when executing the command.

```shell
mvn appengine:deploy
```
5. Check that it is up and running and responding with a 200 or 204 by executing a curl, replace <PROJECT ID> and <GA TRACKING ID> with yours.

```shell
curl 'https://<YOUR PROJECT ID>.appspot.com/collect/<GA TRACKING ID>/' --data-binary 'test' -i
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

# 4. Infrastructor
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

# 5. Processor

1. Clone the datahem.processor repository

```shell
git clone https://github.com/mhlabs/datahem.processor.git
cd datahem.processor
```
2. You can either compile and execute a processing job directly or compile and create a template and then execute the template.
    1. [Process Google Analytics Data (Measurement Protocol)](https://github.com/mhlabs/datahem.processor/blob/master/src/main/java/org/datahem/processor/measurementprotocol/README.md)
    2. [Stream data to backup](https://github.com/mhlabs/datahem.processor/blob/master/src/main/java/org/datahem/processor/pubsub/backup/README.md)

