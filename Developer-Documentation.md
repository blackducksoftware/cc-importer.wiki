## Main class

com.blackducksoftware.tools.ccimport.CCIProjectImporterHarness

## Configuration classes

com.blackducksoftware.tools.ccimporter.config.CCIConfigurationManager, com.blackducksoftware.tools.ccimporter.config.ProtexConfigManager, com.blackducksoftware.tools.ccimporter.config.CodeCenterConfigManager

## Modes

* Single Protex server mode: CCISingleServerProcessor
* Multiple Protex server mode: CCIMultiServerProcessor

## Concurrency

CCISingleServerProcessor.performSynchronize() starts and monitors multiple threads to import different subsets of the list of projects.

## Results Report

CCIReportGenerator generates a results report.
