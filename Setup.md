# 1. General
Skip the first 2 steps if you already have a suitable project linked to a billing account.

1. [Create a project](https://cloud.google.com/resource-manager/docs/creating-managing-projects#creating_a_project) to host your datahem solution.

2. [Enable billing for your project](https://cloud.google.com/billing/docs/how-to/modify-project#enable_billing_for_a_project) 

# 2. Collector

1. Follow the ["Before you begin" section in "Quickstart for Java 8 for App Engine Standard Environment"](https://cloud.google.com/appengine/docs/standard/java/quickstart#before-you-begin). Be careful when selecting the region since you can't change it later.

2. Clone the collector repository

```shell
git clone https://github.com/mhlabs/datahem.collector.git
```

3. Change directory to the cloned folder and edit your [datahem.collector/src/main/webapp/web.xml](https://github.com/mhlabs/datahem.collector/blob/master/src/main/webapp/WEB-INF/web.xml) to use your Google Analytics tracking id ([Find your Google Analytics tracking ID](https://support.google.com/analytics/answer/1008080?hl=en)).

```xml
  <servlet>
    <servlet-name>MeasurementProtocolServlet</servlet-name>
    <servlet-class>org.datahem.collector.CollectorServlet</servlet-class>
    <init-param>
            <param-name>pubSubTopicId</param-name>
            <param-value>UA-1234567-89</param-value><!-- change this value to your GA TRACKING ID! -->
    </init-param>
  </servlet>
  
  <!-- one servlet-mapping per source -->
  <servlet-mapping>
    <servlet-name>MeasurementProtocolServlet</servlet-name>
    <url-pattern>/collect/UA-1234567-89/</url-pattern><!-- change this value to your GA TRACKING ID! -->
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
