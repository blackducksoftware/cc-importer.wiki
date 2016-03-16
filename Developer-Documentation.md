## Main class

com.blackducksoftware.tools.ccimport.CCIProjectImporterHarness

## Configuration classes

com.blackducksoftware.tools.ccimporter.config.CCIConfigurationManager, com.blackducksoftware.tools.ccimporter.config.ProtexConfigManager, com.blackducksoftware.tools.ccimporter.config.CodeCenterConfigManager

## Modes

* Single Protex server mode: CCISingleServerProcessor
* Multiple Protex server mode: CCIMultiServerProcessor

## Concurrency

In "single server" mode (single Protex server), most of the work performed by ccimporter is performed using a producer/consumer/threadpool approach: one task per project; tasks fed to and executed by a pool of threads.
CCISingleServerTaskProcessor.performSynchronize() feeds tasks to the thread pool, and collects results as they finish.

## Results Report

CCIReportGenerator generates a results report.

## Plugin Mechanisms

There are two places where optional code can be plugged in:
* AppAdjuster: a plugin to modify an application after import/sync. An AppAdjuster implements the com.blackducksoftware.tools.ccimport.appadjuster.AppAdjuster interface. The NumericPrefixedAppAdjuster adjusts custom attribute values on just-imported/synchronized applications.
* Component Change Interceptor: a plugin that gets called before/after each component add/delete, giving it an opportunity to take action based on which components are being added/deleted to/from an application. An Interceptor implements the com.blackducksoftware.tools.ccimport.interceptor.CompChangeInterceptor interface. The SalvageRemediationData component change interceptor salvages remediation data from about-to-be-deleted deprecated component requests, and copies it to just-added replacement component requests.