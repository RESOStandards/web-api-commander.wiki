# Background
The RESO Commander is an automated, cross-platform testing tool written in Java that uses [Cucumber BDD](https://cucumber.io/) for Data Dictionary and Web API acceptance testing. IntelliJ has a plugin for running Cucumber tests, which provides a testing GUI that's easy to work with and also provides debugging support. 

This walk-through provides information on how to configure your local environment to run the RESO Data Dictionary 1.7 tests that are used during certification, as well as how to create reports and interpret the results.

# Configuration

## Step 1: Clone the RESO Commander Repository
If you haven't done so already, clone the RESO Commander project to your local machine. 

`$ git clone https://github.com/RESOStandards/web-api-commander.git`

Alternatively, you can clone the Commander project using the IntelliJ IDE, but it requires setting up GitHub in the IDE. It's often easier to do this from the command line.

## Step 2: Download IntelliJ
Download IntelliJ [here](https://www.jetbrains.com/idea/download/). 

You can use the (free) Community Edition to run the tests. There are versions for Windows, MacOS, and Linux. 

## Step 3: Open New Project
When you first start IntelliJ, it will ask whether you want to create a new project, open an existing project, or check out code from a repository. 

Choose *Open or Import* and select the folder that you downloaded the source code to. 

![Screenshot: Open an Existing Project](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/open-project.png)

You will need a Java JDK installed to run the tests. [Here are instructions](https://www.jetbrains.com/help/idea/creating-and-running-your-first-java-application.html#create-project) for how to set it up in IntelliJ. You only need to follow step 3 in the section linked to. Open JDK is recommended.

## Step 4: Install Plugins
In order to run Cucumber tests, you'll need to install plugins. 

In the IntelliJ IDE, go to File > Settings and navigate to the Plugins option, then search for **Cucumber** in the Marketplace:

![Screenshot: Install Plugins](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/plugins.png)

Install the **Cucumber for Java** plugin. When you do this, you will be shown the following screen asking you to install **Gherkin** as well:

![Screenshot: Install Gherkin Plugin](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/gherkin.png)

Select Install to proceed.

# Data Dictionary 1.7 Certification
Now that IntelliJ and Cucumber have been installed, you'll need to create a configuration for each separate certification you'd like to run. Many people will only need one Data Dictionary configuration, but if you have more than one you can copy the existing configs and create new ones. 

## Creating Data Dictionary 1.7 Configuration
To create your first Data Dictionary 1.7 configuration, locate the configuration menu in IntelliJ. This should be along the top bar in the IDE, and will look similar to the following:

![Screenshot: Configuration Screen 1](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/config-menu-1.png)

The screenshot above shows an existing configuration called "commander." If this is the first time you're using IntelliJ on your local machine, your options may be slightly different. 

### Edit Configurations
Select the menu and you should see an **Edit Configurations** option:

![Screenshot: Edit Configurations](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/config-menu-2.png)

Select the **Edit Configurations** option, and something similar to the following will appear:

![Screenshot: Add Cucumber Config](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/create-cucumber-dd-tests.png)

### Add Data Dictionary 1.7 Configuration
Select the **+** option and a configuration screen similar to the following will appear: 

![Screenshot: DD 1.7 Config](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/create-dd-17-config.png)

Enter the following values:

| **Setting**       | **Value**      |
| ------------- | ---------- |
| Main Class | io.cucumber.core.cli.Main |
| Glue | org.reso.commander.test.stepdefs |
| Feature or Folder Path | /path/to/web-api-commander/src/test/java/org/reso/commander/test/features |
| VM Options | -DpathToRESOScript=/path/to/your/data-dictionary-1.7.resoscript -DshowResponses=true |
| Program Arguments | --plugin org.jetbrains.plugins.cucumber.java.run.CucumberJvm4SMFormatter --strict |
| Working Directory | (leave this blank) |
| Environment Variables | (leave this blank) |
| Use classpath of module | web-api-commander.main |
| JRE | Default (should be 1.8, 10, or 11) |

_**RESOScript Files:** the `-DpathToRESOScript` should point to a RESOScript file containing the configuration for your server. This file contains credentials, which can be either an OAuth2 token or Client Credentials and a server URL. [A template file exists here](https://github.com/RESOStandards/web-api-commander/blob/master/sample-data-dictionary.1.7.0.resoscript)._

Once you have entered these values, press OK to save the configuration. You should be able to run the tests at this point.

# Running RESO Data Dictionary 1.7 Tests
There should be a green "play" arrow in your IntelliJ environment, usually near the top right of the IDE window. This is how to start the tests. 

![Play Arrow](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/play-button.png)

The environment will build the necessary code and run the tests:

![Run Tests](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/run-tests.png)

The testing tool will output relevant messages at each important step, or when there are error messages. If the tests pass, the output will look similar to the following:

![Tests Passed](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/tests-pass.png)

You can expand each of the steps, and right click and run or debug each one individually. In Data Dictionary terminology, a Resource is a Cucumber Feature, and a Field is a Scenario. Each Scenario has many steps. 

# What if the Tests Don't Pass?
The [Data Dictionary Testing Specification](https://docs.google.com/document/d/15DFf9kDX_mlGCJVOch2fztl8W5h-yd18N0_03Sb4HwM/edit?usp=sharing) outlines exactly what's being tested, but generally it's the following:

## Metadata Requests and OData Validation
* [Make a metadata request](https://docs.google.com/document/d/15DFf9kDX_mlGCJVOch2fztl8W5h-yd18N0_03Sb4HwM/edit#heading=h.l0ds19i4kcep) using an OAuth2 token or client credentials.
* [Validate the XML response](https://docs.google.com/document/d/15DFf9kDX_mlGCJVOch2fztl8W5h-yd18N0_03Sb4HwM/edit#heading=h.evm2d6urqz93) using OASIS-published XSDs to ensure it's in the OData XML Metadata format, that it conforms to naming conventions and special character restrictions, that each resource has a key and that each resource is well-defined, and checking to see that any other declared types or local features a provider uses pass OData compliance rules.

## Additional Diagnostics
There are additional IntelliJ tools that can be useful if OData validation fails. The OASIS XSDs are committed to the GitHub repository so that validation may be done locally.

### OASIS XSD Validation
The local XSD files from OASIS are shown in the following screenshot. They can be found in the path `src/main/resources` relative to the root of the project, and are called `edm.4.0.errata03.xsd` and `edmx.4.0.errata03.xsd`. The first time you try and open an XML Metadata file, you will be prompted to resolve the referenced schema. Point IntelliJ to these files if it doesn't find them automatically.

![OASIS XSDs](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/oasis-xsds.png)

### Viewing XML Metadata in IntelliJ with XSD Validation
IntelliJ uses the OASIS XML Schema Definition files, and will raise issues when there are syntax errors in the XML Metadata. In the following example, a space was added in the enumeration name "Door Features" which is invalid in OData and causes an error: 

![Metadata Validation Errors](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/validate-reference-metadata.png)

You will also notice that TODOs have been generated in lookups without any enumerations. If you use the RESO reference metadata for your own server and don't have these lookups defined, you should remove them as the keys are made up placeholders to conform to OData's validation rules while still providing a placeholder for the underlying field.

## RESO Compliance
Here is a summary of the Data Dictionary 1.7 testing rules:
* At least one of the supported resources in the Data Dictionary MUST be present. This means Property, Member, Office, etc. [See: RESO Data Dictionary 1.7 Wiki.](https://ddwiki.reso.org/display/DDW17)
* For each resource, the data types of each field are checked to make sure they match what's in the Dictionary. [This is outlined in the testing specification](https://docs.google.com/document/d/15DFf9kDX_mlGCJVOch2fztl8W5h-yd18N0_03Sb4HwM/edit#heading=h.ytsgiaioc8hv), and is part of RCP-031 in the RESO Web API.
* For RESO standard fields, the system checks if synonyms (disallowed) are present. If so, the tests will fail.

The primary goal of Data Dictionary 1.7 Certification is to ensure OData compliance and type mappings are correct for anything that was found, which ensures interoperability and compatibility with off-the-shelf tools and libraries, and to create statistics to help drive adoption and provide information for data consumers.

# Reports
There are additional reports provided by a Gradle task that uses the Cucumber Reporting plugin. This is the same task that's [outlined in the README](https://github.com/RESOStandards/web-api-commander#generate-data-dictionary-certification-report) for RESO Data Dictionary certification.

## Configuration of Reporting Gradle Task
IntelliJ shows Gradle tasks on the right hand side menu on many computers. Expand the `reso certification node` in the tree, and find the `generateCertificationReport_DD_1_7` task:

![Gradle Settings](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/configure-gradle-1.png)


Right-click on the `generateCertificationReport_DD_1_7` task and select Edit...

![Gradle Configuration](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/configure-gradle-2.png)

Use the following settings:
| Setting       | Value      |
| ------------- | ---------- |
| Gradle Project | /path/to/web-api-commander |
| Tasks | generateCertificationReport_DD_1_7 |
| VM options | -DpathToRESOScript="/path/to/your/data-dictionary-1.7.resoscript" -Dminimal=true -Dstrict=true |

_**Note:** the `-Dminimal=true` VM options flag removes skipped tests. This allows you to filter for only the tests that have passed or failed. Removing this flag will show skipped tests as errors, as would usually show in most QA suites. However, doing so allows you to see the ratio of passed to skipped for things like Tag reports, discussed in the next section._

Now that your task has been set up, you should be able to run it to generate reports. Double- or right- click and select run to start the task.

## Results
Using the reporting task in the previous section will create the following items in a time-stamped directory relative to the `web-api-commander` project root, for example `DD1.7-results-RESODataDictionary-1.7-202102112202142`:
* Directory: `cucumber-html-reports` - Contains Cucumber Reporting HTML
* Directory: `data-dictionary-1.7.html` - Contains Raw HTML reports
* File: `data-dictionary-1.7.json` - Cucumber test results in JSON format

The Cucumber Reports are what we're interested here. Open one of the HTML files, such as `overview-features.html`:

![Cucumber Report Directory](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/dd-cucumber-results-menu.png)

Opening this file in a browser shows a report similar to the following. Each "Feature" represents a RESO Data Dictionary resource, and each "Scenario" a field:

![Cucumber Reports](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/dd-cucumber-results-1.png)

You can see the individual steps that ran by selecting the down arrow on the top right corner of the page:

![Cucumber Results](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/dd-cucumber-results-2.png)

There is also a Tag report, which shows Data Dictionary Resources, Property Types, and Payloads. 

![Cucumber Tag Report](https://github.com/RESOStandards/web-api-commander/blob/master/.github/help-images/Cucumber-DD-Walkthrough/tag-report.png)


## Interpreting Results
Cucumber tests use "Features" and "Scenarios," which correspond to RESO Data Dictionary resources and fields, respectively.

* In the case above, 264 IDX Payload fields were found across all Data Dictionary 1.7 resources in the server metadata (highlighted in the results).
* There were 604 fields in the Property resource, and 489 fields from the Farm property type.
* You can click on each tag and see the items with that tag that were found in the metadata.