Welcome to the com.castsoftware.uc.artifactsnotinmodules wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
The extension is published under GNU LGPL v3 open source license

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
- [Version](#VR)


## **Introduction**
This Reports provides the list of artifacts that are analyzed in local base, and not part of any modules(Central).

<a name="AIPcompatibility"></a>
## CAST AIP compatibility

This extension is tested on 8.3.6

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
FP supported license key to be used

<a name="Analysis"></a>
### Analysis processing
The extension will work after snapshot level (after all analyzers)

<a name="Checks"></a>
###  Checks to be performed upon analysis
Installing the extension on your schema was run this report and the executioner report will be available in the reports section of the AIP.

<a name="expect"></a>
## What results can you expect?

We have used the local.CTT_OBJECT_APPLICATIONS.properties=0 (internal artifact of analysis) those should be covered by modules in Central, So we use the translation table in central and only focus on last snapshot and report those artifact that are not part of modules.

Reported columns:

* local.object_id
* local.object_name
* local.object_fullname
* local.object_file_path

**Query Used to get Objects From Local:**
select * from cdt_objects where object_id in (
            select distinct object_id
            from ctt_object_applications
            where properties=0);

**Query used to find if those objects are present in Central:**
select site_object_id   
            from dss_translation_table 
            where object_id in  (select object_id from dss_object_info where snapshot_id = (select max(snapshot_id) from dss_object_info ) and site_object_id in {Objects From Local Using above query})
 
<a name="Bat"></a>
## How to use Bat File
If we forgot to use the extension during analysis/snapshot time, in that situation we can use the bat tool to get the same output. Points to check before using bat tool.
1.	Bat tool will be available in the same extension which has been downloaded from the CASTEXTEND/Extension Downloader with the name of "castsoftware.uc.TransactionCompleteness".
2.	In this folder "onboarding.bat" file available.
3.	Right click and open in notepad++.
4.	Provide the required details and then execute it.

<a name="KnownIssues"></a>
## Known issues
* none reported. Please report the issues to tooling team

<a name="Limitations"></a>
## Limitations and potential enhancements
add any if known enhancement

<a name="VR"></a>
## Versions
Version 1.0.3

<a name="RN"></a>
##  Release Notes
Version 1.0.3 