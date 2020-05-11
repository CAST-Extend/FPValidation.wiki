Welcome to the FPValidation wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. <br/>Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to use Bat File](#Bat) 
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

## **Introduction**

The Validation Extension executes page displays the results for the application having been run automatically as part of the after_snapshot extensions. The detail of the validation check results and actions are shown and explained below. <br/>Once the validation results have been reviewed the "Delivery advice (by Consultant) can be selected "Ready for Delivery" or "Rework Required".


<a name="situation"></a>
##  In what situation should you install this extension?
This extension should be used for an application which will be onboarded/re-scanned through AIP Console.  


<a name="AIPcompatibility"></a>
## CAST AIP compatibility

This extension is tested in AIP Console 1.14.x on AIP Core 8.3.x

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here :
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
Source preparation and analysis configuration instructions
FP supported license key to be used.

config.properties file is also available in the same folder which contains the threshold value for calculating the AEFP/AETP ratio. Please do not delete this it will impact or raise an error during snapshot.

<a name="Analysis"></a>
### Analysis processing
The extension will work after snapshot level (after all analyzers).

<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in Details Section of AIP Console and "Execute" tab of CMS in "Reports and Logs" section with a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?

This extension contains a set of queries which will be run against the Schema of an application and the output will be delivered in the form of Excel Workbook.<br/>
**Focus of this Extension is:**
The output Excel consists of Summary report for below indicators and the detail reports for few checks: 
* AEFP/AETP Ratio: Provides the AEFP vs AETP Ratio. This ratio determines application’s functionality vs the technical aspects. This check will be passed if AEFP is greater than 70% else failed.
* Large SCC Group check: Provides the list of objects that form the Large SCC group. This check will be passed if there is no such group else failed.
* Artifact Coverage: Provides the percentage coverage of artifacts which are part of transactions. This check will be passed if more than 30% of artifacts are part of transaction else failed.
* Empty Txn Ratio: Provides the ratio of Empty vs non – empty transactions. This check will be passed if less than 10% transaction are empty else failed.
* TFP to DFP Ratio: Provides the ratio between Transaction Function Points vs Data Function Points. This check will be passed if TFP to DFP ration is in between 2% to 4% else failed.
* Dropped and recreated artifacts: Provides the dropped and recreated artifacts percentage between 2 versions of analysis. This check will be passed if the ratio is greater than 0% to less than or equal to 2% else failed.
* Delta Data Functions: Provides the variation in Data functions between 2 versions of analysis. This check will be passed if the Data Functions/Number of Tables is less than 6 else failed.
* AEFP Transaction moved to AETP: Provides the data about the objects which were involved in functionality (Function Points) earlier but are now moved to technical points. This check will be passed if no such objects are found else failed.



<a name="Bat"></a>
## How to use the BAT script
A script is available to execute the extension independently of the analysis and the snapshot generation. It is available with the extension. It is located in the folder where the extension is installed.

Before using the script:
Points to check before using BAT script.
1. Open onboarding.bat in an editor;
2. Adapt the variable values and the path to your environment;. 
3. Save your changes.

Note that there is also a file names config.properties. It defines the threshold value for checking the AEFP/AETP ratio. You should not delete this file.
<a name="KnownIssues"></a>
## Known issues
- None

<a name="Limitations"></a>
## Limitations and potential enhancements
- None

<a name="RN"></a>
##  Release Notes
#### Version 1.0.0
- Initial publication
#### Version 1.0.1
Modified validation checks
#### Version 1.0.2
Modified Empty Trnx validation checks

#### Version 1.0.3
Modified validation checks and added the disable mailing functionality

