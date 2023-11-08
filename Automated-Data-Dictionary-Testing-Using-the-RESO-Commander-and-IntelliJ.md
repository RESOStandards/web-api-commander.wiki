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

![Screenshot: Open an Existing Project](https://github.com/RESOStandards/web-api-commander/assets/535358/427427b0-798d-47a1-8a55-87a57c6b9685)

You will need a Java JDK installed to run the tests. [Here are instructions](https://www.jetbrains.com/help/idea/creating-and-running-your-first-java-application.html#create-project) for how to set it up in IntelliJ. You only need to follow step 3 in the section linked to. Open JDK is recommended.

## Step 4: Install Plugins
In order to run Cucumber tests, you'll need to install plugins. 

In the IntelliJ IDE, go to File > Settings and navigate to the Plugins option, then search for **Cucumber** in the Marketplace:

![Screenshot: Install Plugins](https://github.com/RESOStandards/web-api-commander/assets/535358/97ce23a4-a851-465a-9cab-2b6f906b425e)

Install the **Cucumber for Java** plugin. When you do this, you will be shown the following screen asking you to install **Gherkin** as well:

![Screenshot: Install Gherkin Plugin](https://github.com/RESOStandards/web-api-commander/assets/535358/07f2c42f-b843-450a-91ad-fa0e69837fdb)

Select Install to proceed.

# Data Dictionary 1.7 Certification
Now that IntelliJ and Cucumber have been installed, you'll need to create a configuration for each separate certification you'd like to run. Many people will only need one Data Dictionary configuration, but if you have more than one you can copy the existing configs and create new ones. 

## Creating Data Dictionary 1.7 Configuration
To create your first Data Dictionary 1.7 configuration, locate the configuration menu in IntelliJ. This should be along the top bar in the IDE, and will look similar to the following:

![Screenshot: Configuration Screen 1](https://github.com/RESOStandards/web-api-commander/assets/535358/255450fd-af15-4bc0-8c31-bdd422376f82)

The screenshot above shows an existing configuration called "commander." If this is the first time you're using IntelliJ on your local machine, your options may be slightly different. 

### Edit Configurations
Select the menu and you should see an **Edit Configurations** option:

![Screenshot: Edit Configurations](https://github.com/RESOStandards/web-api-commander/assets/535358/a248ccde-8689-40a6-8589-8b31c1c5d426)

Select the **Edit Configurations** option, and something similar to the following will appear:

![Screenshot: Add Cucumber Config](https://github.com/RESOStandards/web-api-commander/assets/535358/d6cbdcf8-74a5-4cb1-a8b1-2989782a5d0a)

### Add Data Dictionary 1.7 Configuration
Select the **+** option and a configuration screen similar to the following will appear: 

![Screenshot: DD 1.7 Config](https://github.com/RESOStandards/web-api-commander/assets/535358/f03b52bb-ba58-4a38-b210-798d89a1f77a)


Enter the following values:

| **Setting**       | **Value**      |
| ------------- | ---------- |
| Main Class | `io.cucumber.core.cli.Main` |
| Glue | `org.reso.commander.test.stepdefs` |
| Feature or Folder Path | `/path/to/web-api-commander/src/test/java/org/reso/commander/test/features` |
| VM Options | `-DpathToRESOScript=/path/to/your/data-dictionary-1.7.resoscript -DshowResponses=true` |
| Program Arguments | `--plugin org.jetbrains.plugins.cucumber.java.run.CucumberJvm4SMFormatter --strict` |
| Working Directory | (leave this blank) |
| Environment Variables | (leave this blank) |
| Use classpath of module | `web-api-commander.main` |
| JRE | Default (should be 1.8, 10, or 11) |

_**RESOScript Files:** the `-DpathToRESOScript` should point to a RESOScript file containing the configuration for your server. This file contains credentials, which can be either an OAuth2 token or Client Credentials and a server URL. [A template file exists here](https://github.com/RESOStandards/web-api-commander/blob/main/sample-data-dictionary.resoscript)._

Once you have entered these values, press OK to save the configuration. You should be able to run the tests at this point.

# Running RESO Data Dictionary 1.7 Tests
There should be a green "play" arrow in your IntelliJ environment, usually near the top right of the IDE window. This is how to start the tests. 

![Play Arrow](https://github.com/RESOStandards/web-api-commander/assets/535358/58711121-a7a5-4f0a-b859-3d26418f5f7c)

The environment will build the necessary code and run the tests:

![Run Tests](https://github.com/RESOStandards/web-api-commander/assets/535358/837523ab-8335-4f35-8825-3db8446e932e)

The testing tool will output relevant messages at each important step, or when there are error messages. If the tests pass, the output will look similar to the following:

![Tests Passed](https://github.com/RESOStandards/web-api-commander/assets/535358/fe0a80b5-0f38-4cab-9d93-6511d86227a7)

You can expand each of the steps, and right click and run or debug each one individually. In Data Dictionary terminology, a Resource is a Cucumber Feature, and a Field is a Scenario. Each Scenario has many steps. 

# What if the Tests Don't Pass?
The [Data Dictionary Testing Specification](https://github.com/RESOStandards/transport/blob/main/data-dictionary.md) outlines exactly what's being tested, but generally it's the following:

## Metadata Requests and OData Validation
* Make a metadata request using an OAuth2 token or client credentials.
* Validate the XML response using OASIS-published XSDs to ensure it's in the OData XML Metadata format, that it conforms to naming conventions and special character restrictions, that each resource has a key and that each resource is well-defined, and checking to see that any other declared types or local features a provider uses pass OData compliance rules.

## Additional Diagnostics
There are additional IntelliJ tools that can be useful if OData validation fails. The OASIS XSDs are committed to the GitHub repository so that validation may be done locally.

### OASIS XSD Validation
The local XSD files from OASIS are shown in the following screenshot. They can be found in the path `src/main/resources` relative to the root of the project, and are called `edm.4.0.errata03.xsd` and `edmx.4.0.errata03.xsd`. The first time you try and open an XML Metadata file, you will be prompted to resolve the referenced schema. Point IntelliJ to these files if it doesn't find them automatically.

![OASIS XSDs](https://github.com/RESOStandards/web-api-commander/assets/535358/143119fd-89c3-40cb-9169-216e6c3ae14c)

### Viewing XML Metadata in IntelliJ with XSD Validation
IntelliJ uses the OASIS XML Schema Definition files, and will raise issues when there are syntax errors in the XML Metadata. In the following example, a space was added in the enumeration name "Door Features" which is invalid in OData and causes an error: 

![Metadata Validation Errors](https://github.com/RESOStandards/web-api-commander/assets/535358/17ba51a7-2ac6-49d4-ad80-3f9bb89e41b1)

You will also notice that TODOs have been generated in lookups without any enumerations. If you use the RESO reference metadata for your own server and don't have these lookups defined, you should remove them as the keys are made up placeholders to conform to OData's validation rules while still providing a placeholder for the underlying field.

## RESO Compliance
Here is a summary of the Data Dictionary 1.7 testing rules:
* At least one of the supported resources in the Data Dictionary MUST be present. This means Property, Member, Office, etc. [See: RESO Data Dictionary 1.7 Wiki.](https://ddwiki.reso.org/display/DDW17)
* For each resource, the data types of each field are checked to make sure they match what's in the Dictionary. This is part of RCP-031 in the RESO Web API.
* For RESO standard fields, the system checks if synonyms (disallowed) are present. If so, the tests will fail.

The primary goal of Data Dictionary 1.7 Certification is to ensure OData compliance and type mappings are correct for anything that was found, which ensures interoperability and compatibility with off-the-shelf tools and libraries, and to create statistics to help drive adoption and provide information for data consumers.

# Reports
There are additional reports provided by a Gradle task that uses the Cucumber Reporting plugin. See `build/certification/reports`.
