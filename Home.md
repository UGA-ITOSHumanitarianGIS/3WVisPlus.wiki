Hello! Hadi! Guten tag!, Bonjour!, Hola!, مرحبا!, Xin chào!, Annyeong! Hujambo!, Konnichiwa! 你好!.....

## Overview
This Wiki is dedicated to visualizations created for humanitarian planning by UGA CVIOG ITOS and humanitarian teams, as generously supported by the American People through the United States Agency for International Development. 

For ways to describe situations and aspects of communities that may help determine needs and appropriate remediation in responses, there are datasets, resources and platforms available help.

[The humanitarian data exchange](https://humdata.org) site has charts of datasets that may describe a situation more meaningfully than a raw spreadsheet. Also available on that platform is the [Qlik Sense Quick start template](https://data.humdata.org/dataset/qlik-sense-template-cod-mli), deployed with Mali data. As described in more detail in the [ReadMe](https://github.com/UGA-ITOSHumanitarianGIS/3WVisPlus), this provides a means for users to work with datasets on their own in the Qlik Sense application and has initial application data and visualization features loaded as a set of tips or as a guide while the information is useful as well.

## Integration Example
[DEEP](https://beta.thedeep.io/) is a platform in beta that helps create catalogs based on analysis frameworks for projects across organizations in the humanitarian community. The Qlik Sense Desktop Quick Start template uses csv data from HDX. There are other sources supported as well and this includes DEEP. Because DEEP has implemented an API, the real time information from that platform available in the API may be combined with the Quick Start visualization that has meaningful COD and 3W organization level data. Pretty Cool!


## How to Add DEEP data into Qlik


Here is how to add DEEP data into Qlik (assumes the [quick start template](https://data.humdata.org/dataset/qlik-sense-template-cod-mli) is already installed)

1. Open the Qlik Sense Desktop application
2. Click on the COD Mali Template app in the hub window
3. Click on the Add Data option from the application menu
4. The thumbnail options of connectors shows a REST choice. Click on the REST connector thumbnail
5. The Create Connection - REST dialog appears with input and options lists to specify the connection details. Enter the information as follows:

**URL:** https://api.thedeep.io/api/v1/analysis-frameworks/

**Timeout:** 30

**Method:** GET

**HTTP Protocol:** 1.1

**Auto detect response type:** checked

**Check response type during "Test Connection":** checked

**Authentication:** Basic

**User Name:** <your DEEP credentials>

 Note: if you log in to DEEP with your humanitarian id credentials, then you will need to set a new password [(see here)](https://deephelp.zendesk.com/hc/en-us/articles/360013945651-Password-reset) and enter the password here. 

**Password:** <your DEEP password>


**Skip server certificate validation:** checked

**Use certificate:** No

**Trusted locations Name:** blank Value: blank

**Query Parameters:** Name: blank Value: blank

**Add missing query parameters to final request:** blank

**Query Headers Name:** blank Value: blank

**Pagination type:** None

**Security Allow response headers:** checked

**Security Allow https only:** checked

**Redirect URL Whitelist Name:** blank Value: blank

**Name:** <enter the connection name> **_suggestion:** DEEP Analysis Frameworks_


6. Click Create. The dialog will disappear and the once the connection is made, a Response window shows the response details. The data is not added yet. 

7. In the Tables list on the Response window, click the list of tables to add, for example, root and results, which you may have to expand as with a tree view.

8. Click "Add Data". A "Finish adding data" dialog with an "Analyzing data" message appears. There may be subsequent messages from this analysis. This may take several seconds or even a minute to complete.










