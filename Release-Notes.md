### Version 1.4.6
* SalvageRemediationData component change interceptor: Fixed handling of encrypted db password

### Version 1.4.5
* Replaced EProperties with Apache Commons Configuration.

### Version 1.4.4
* SalvageRemediationData: added support for versions of CC older than 7.1.1 (salvage.rem.data.set.unreviewed.as.null config property).

### Version 1.4.3
* Added the ability to plug in an optional interceptor, that pre- and post-processes components adds/deletes.
* Added an interceptor (SalvageRemediationData) that salvages vulnerability remediation metadata (target remediation data, actual remediation data, status, comment) by copying it from deprecated components deleted from the BOM to corresponding replacements components added to the BOM.
* Added an interceptor (SalvageRemediationDataAndCompCustAttrData) that does everything SalvageRemediationData does PLUS copies component custom attribute data from deprecated components deleted from the BOM to corresponding replacements components added to the BOM.

### Version 1.4.2
* Fixed an issue that caused import to fail when application exists, but is not associated with the Protex project.

### Version 1.4.1
* Implemented a producer/consumer multi-threading approach that will optimize runtime more consistently.
* Remediated theoretical vulnerabilities CVE-2014-0114 and CVE-2015-6420.

### Version 1.4.0
* Open Sourced.

### Version 1.3.2
* Fixed a bug that caused cc-import to fail when a component within an imported Protex project BOM had no license.

### Version 1.3.1
* Moved fetching of BOM refresh date to the multi-threaded code for faster performance.
* Use new SDK calls (vs. SQL) to access last validation date, project/app associations.

### Version 1.3.0
* This version requires Protex 7.0.2 or later and Code Center 7.0 or later.
* Migrated to Protex 7.0.2 SDK and Code Center 7.0 SDKs.

### Version 1.2.5
* Better error reporting when no valid projects are provided in protex.project.list
* A single instance of the AppAdjuster object (if used) is now shared by all threads, to allow synchronization of methods/code for thread-safety.

### Version 1.2.4
* Fixed bug: cc.submit.request was controlling whether or not components are added, rather than validate.requests.add
* Now allows spaces after commas separating projects in project list in config file.

### Version 1.2.3
* Fixed bug where certain operating systems were unable to parse XML configuration file for multi-server capability.

### Version 1.2.2
* Option to produce a list of newly-created apps

### Version 1.2.1
* Improved exception handling for single server multi-threaded mode.

### Version 1.2.0
* Single server mode: Ability to split up the project list into subsets, and process the subsets in parallel, by setting num.threads to a value greater than 1.

### Version 1.1.1
* Ability to use a config file (first argument) for the config, and specify the project list on the command line (–project <comma-separated project;version list>)

### Version 1.1.0
* Consolidates incremental releases 1.0.1-1.0.9 into a minor release
* Enhancements to the NumericPrefixedAppAdjuster (the relevance of this is limited to those using that optional plugin): Now supports generation of a file containing a list of created applications.

### Version 1.0.9
* Ability to specify, via new optional property protex.project.name.filter, a project name regex filter. Projects whose name does not match are skipped.
* Ability to specify, via boolean property revalidate.after.changing.bom, that validation should be re-run after the CC app BOM is changed.
* Ability to specify, via boolean property app.adjuster.only.if.bomedits, that the custom app adjuster (if configured), should only be run on an app if changes are made to its BOM.

### Version 1.0.8
* Enhancements to the NumericPrefixedAppAdjuster (the relevance of this is limited to those using that optional plugin): Now supports application descriptions that include the separator character.

### Version 1.0.7
* Option to attempt to fix an invalid association in Code Center (such as with a Protex server that has gone offline).

### Version 1.0.6
* Enhancements to the NumericPrefixedAppAdjuster (the relevance of this is limited to those using that optional plugin).

### Version 1.0.5
* Added the ability to (optionally) configure a class responsible for modifying applications after they are sync'd.

### Version 1.0.4.1
* Smart validate now works for either some or all projects

### Version 1.0.4
* Added "sync report" mode, which compared Protex projects and Code Center applications, and reports on any differences it finds. 
* Ignore existing association mode added
* Fix for required cc.protex.name in multi-server mode

### Version 1.0.2
* Option to delete Code Center requests
* Summary report at the end of each run that includes:
* Total metrics for validations, imports
* Total number of requests/added deleted
* Total number of failed imports and validations with names.

### Version 1.0.1
* SolEng Common Framework now drives configuration
* Multi-Protex support added 
* Simplified usage
* Minor bug fixes
* Please see new usage for details
* Option to turn off and on the validation process.
