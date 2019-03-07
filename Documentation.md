Welcome to the com.castsoftware.uc.artifactsnotinmodules wiki!

This Reports provides the list of artifacts that are analyzed in local base, and not part of any modules(Central).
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
 
How to use Bat File
If we forgot to use the extension during analysis/snapshot time, in that situation we can use the bat tool to get the same output. Points to check before using bat tool.
1.	Bat tool will be available in the same extension which has been downloaded from the CASTEXTEND/Extension Downloader with the name of "castsoftware.uc.TransactionCompleteness".
2.	In this folder "onboarding.bat" file available.
3.	Right click and open in notepad++.
4.	Provide the required details and then execute it.
