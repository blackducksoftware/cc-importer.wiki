# Summary
Provides the ability to import all or a specific list of projects from Protex to Code Center.
There are two modes: Single (Protex) Server, and Multi (Protex) Server.
You can configure in an optional AppAdjuster, which modifies the app after the import/sync is done. Currently there is one AppAdjuster available, NumericPrefixedAppAdjuster, designed with compatability with the Enterprise Utility Suite in mind.
There are many configuration options for controlling the details of what happens, but the sequence of operations for a typical run is: For each Protex project:

1. Import: Create the Code Center application, if it does not already exist.
1. If it looks like the project may have been changed since the last validation (see "validate.application.smart"):

  * Validate, to get a list of differences (if any) in the Protex project BOM relative to the Code Center application BOM.

1. If there are BOM differences: 

  * Perform component add/deletes to synchronize the BOMs
  * Optionally perform a second validation (to ensure the validation status of the application ends up = PASSED)

1. If configured: Run the configured AppAdjuster to make adjustments to the application

# USAGE for version 1.X.X and above:

* Unpack the zip file and execute the batch or shell script inside the /bin/ directory
* Provide full path of configuration files or use command line arguments (see below for valid arguments)
  * Except for the case below, you must use either a configuration file (first/only argument) or command line arguments, but not both.
  * The exception to the rule above is that the following usage is supported starting in version 1.1.1. In this use case, the project list specified in the config file (if any) is overridden by the project list specified on the command line after the --project argument.

``<cc-import command> <config filename> --project <comma-separated project;version list>``

* For multi-protex support, your configuration file must contain the following property:
  * server.list.location - This is the name of the server XML file relative to the configuration file.
  * server XML file - This is the file that defines your servers, the format of which is defined below.
  * Command line driven option does not offer multi-protex support.
* An example configuration file can be found within the /properties/ directory

## Password Encryption
Configuration file contain Protex and Code Center passwords, configured via properties of the form:
```
<prefix>.password=<value>
```
Possible values for ``<prefix>``: protex, cc.

Passwords are entered in plain text, and then (usually) automatically encrypted in-place by the utility the next time it reads the configuration file. When creating a configuration file, set the value of each password to the password in plain text. The first time the utility reads the file, if the property <prefix>.password.isencrypted is not present, it will encrypt the password and insert the property <prefix>.password.isencrypted=true. To change the password, remove the <prefix>.password.isencrypted property, and set <prefix>.password to the password in plain text. To tell the utility to leave the password as plain text, insert <prefix>.password.isencrypted=false.

# Configuration Properties / Command Line Options

For details on the configuration file syntax, please see [Configuration Files](https://github.com/blackducksoftware/common-framework/wiki/Configuration-Files).

Note:  Command line format: ``<option>`` ``<space>`` ``<value>``

* URL of your Protex server
  * Property name: protex.server.name
  * Command line option: --p-server
  * Required: Yes, for single server mode
  * Default: N/A

* Protex login name
  * Property name: protex.user.name
  * Command line option: --p-username
  * Required: Yes, for single server mode
  * Default: N/A

* Password for that account
  * Property name: protex.password
  * Command line option: --p-password
  * Required: Yes, for single server mode
  * Default: N/A

* URL of your Code Center server
  * Property name: cc.server.name
  * Command line option: --cc-server
  * Required: Yes, for single server mode
  * Default: N/A

* Code Center login name
  * Property name: cc.user.name
  * Command line option: --cc-username
  * Required: Yes, for single server mode
  * Default: N/A

* Password for that account
  * Property name: cc.password
  * Command line option: --cc-password
  * Required: Yes, for single server mode
  * Default: N/A

* Name of the Protex configuration inside Code Center
  * Property name: cc.protex.name
  * Command line option: --protex-name
  * Required: Yes, for single server mode
  * Default: N/A

* The version that will be used for newly created application
  * Property name: cc.default.app.version
  * Command line option: --default-app-version
  * Required: Yes
  * Default: N/A

* Name of the Code Center workflow that will belong to the application
  * Property name: cc.workflow
  * Command line option: --workflow
  * Required: Yes
  * Default: N/A

* The Code Center account that will be assigned to this application
  * Property name: cc.owner
  * Command line option: --owner
  * Required: Yes
  * Default: N/A

* True/False as to whether the components for your application should be submitted
  * Property name: cc.submit.request
  * Command line option: --submit
  * Required: No
  * Default: false

* Whether to proceed with validation of newly created application
  * Property name: validate.application
  * Command line option: --validate
  * Required: No
  * Default: false

* True/False. If true, activates a date checking algorithm that performs a validation only if the Protex BOM Refresh date is newer than the last validation date. This can significantly increase performance as this only performs costly validations against those applications which really need it.
  * Property name: validate.application.smart
  * Command line option: N/A
  * Required: No
  * Default: false

* Custom list of projects. Optional versions can be included in the list (following ;):
Comma separated pair of name and (optionally) version. If version is not supplied, the value of
cc.default.app.version is used.
Format ``<projectName>;<version>,<projectName2>;<version2>,etc``
  * Property name: protex.project.list
  * Command line option: --project
  * Required: Leave blank for ALL projects
  * Default: blank (= all projects)

* As part of the validation process, enable true if you want components found only in Protex to be added
  * Property name: validate.requests.add
  * Command line option: N/A
  * Required: No
  * Default: true

* As part of the validation process, enable true if you want requests found only in Code Center to be deleted
  * Property name: validate.requests.delete
  * Command line option: N/A
  * Required: No
  * Default: false

* Location of server.xml file
  * Property name: server.list.location
  * Command line option: N/A
  * Required: Yes, for multi server mode
  * Default: blank

* Generate report. If set to true, instead of synchronizing Protex and Code Center, the utility generates a report that shows any application/project differences between Code Center and Protex. The report is written to sync_report.xlsx in the working directory from which the utility was run.
  * Property name: generate.report
  * Command line option: N/A
  * Required: No
  * Default: false

* AppAdjuster. If set, this property specifies a class (that implements the AppAdjuster interface) that will be invoked on each application after it is sync'd, giving that code an opportunity to modify the application. This feature is probably of limited use unless/until more AppAdjuster classes are developed.
  * Property name: app.adjuster.classname
  * Command line option: N/A
  * Required: No
  * Default: N/A

* Run the AppAdjuster only if the BOM has been changed. If true, and if app.adjuster.classname points to a valid AppAdjuster: Only runs the AppAdjuster if it changes the CC app BOM
  * Property name: app.adjuster.only.if.bomedits
  * Command line option: N/A
  * Required: No
  * Default: false

* ComponentChangeInterceptor. If set, this property specifies a class (that implements the CompChangeInterceptor interface) that will be invoked to pre/post-process each component add/delete, giving that code an opportunity to take acton based on those adds/delete, and optionally veto the add/delete.
  * Property name: component.change.interceptor.classname
  * Command line option: N/A
  * Required: No
  * Default: N/A
  * Possible values: component.change.interceptor.classname=com.blackducksoftware.tools.ccimport.interceptor.SalvageRemediationData, component.change.interceptor.classname=com.blackducksoftware.tools.ccimport.interceptor.SalvageRemediationDataAndCompCustAttrData
  * Notes: SalvageRemediationData salvages vulnerability remediation metadata (target remediation data, actual remediation data, status, comment) by copying it from deprecated components deleted from the BOM to corresponding replacements components added to the BOM. SalvageRemediationDataAndCompCustAttrData does everything SalvageRemediationData does PLUS copies component custom attribute data from deprecated components deleted from the BOM to corresponding replacements components added to the BOM. Neither will overwrites values that have already been set.

* For the SalvageRemediationData and SalvageRemediationDataAndCompCustAttrData component change interceptors only: Database server name. Tells the SalvageRemediationData the server name of the Protex database server. It uses this to read the deprecated component replacement information. (SDK access will be available in a coming-soon version of Protex.)
  * Property name: protex.db.server
  * Command line option: N/A
  * Required: Only if using the SalvageRemediationData component change interceptor.
  * Default: N/A

* For the SalvageRemediationData and SalvageRemediationDataAndCompCustAttrData component change interceptors only: Option that supports Code Center versions prior to 7.1.1. Tells the SalvageRemediationData plugin to set the Remediation Status to null when Remediation Status is Unreviewed. When running against Code Center versions prior to 7.1.1, set this property to true. Otherwise, omit this property or set it to false.
  * Property name: salvage.rem.data.set.unreviewed.as.null
  * Command line option: N/A
  * Required: No
  * Default: false

* Attempt to fix invalid associations. If true, if validate throws a NoRemoteProjectFoundException (this can happen if the originally-associated Protex server has gone offline), disassociate it, and retry (up to twice).
  * Property name: attempt.to.fix.invalid.association
  * Command line option: N/A
  * Required: No
  * Default: false

* Protex project name filter. To process only projects whose name matches a given regular expression, set this property equal to that regular expression.
  * Property name: protex.project.name.filter
  * Command line option: N/A
  * Required: No
  * Default: N/A

* Revalidate after changing BOM. If true, the utility will attempt to leave each CC application with a validation status = "PASSED". It does this by doing the following:
If, when the import phase completes, the application validation status is not "PASSED", skip smart validation (if enabled) to ensure that validation will be run.
If, after validation, changes are made to the CC app BOM, re-run validation.
  * Property name: revalidate.after.changing.bom
  * Command line option: N/A
  * Required: No
  * Default: false

* Number of threads. In single-server mode: If set, divide the work across this number of client-side threads. It creates a thread pool of the specified size, and then feeds tasks (one project per task) into that thread pool for execution.
In Multi-server mode, this property has no effect.
  * Property name: num.threads
  * Command line option: N/A
  * Required: No
  * Default: 1

# Server List XML Configuration
The XML file should follow the following format:
```
<servers>
    <server>
        <alias>Protex7Test</alias>
        <server.name>http://myProtexServer</server.name>
        <user.name>user@blackducksoftware.com</user.name>
        <password>blackduck</password>
        <application>PROTEX</application>
    </server>
    <server>
        <alias>Seneca7</alias>
        <server.name>http://some.other.server/</server.name>
        <user.name>user@blackducksoftware.com</user.name>
        <password>blackduck</password>
        <application>PROTEX</application>
    </server>
    <server>
        <server.name>http://myCodeCenterserver/</server.name>
        <user.name>ccUser</user.name>
        <password>blackduck</password>
        <application>CODECENTER</application>
    </server>
</servers>
```

# Known Issues

- If a Protex project's Bill of Materials contains a component that is a license, the import for that project will fail.
- If the request process in Code Center contains custom required fields, or if the approvers are set at request time, set the submitRequest to false.