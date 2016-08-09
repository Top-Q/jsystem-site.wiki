# JSystem Automation Framework Functionality

## JRunner Functionality Overview

Once the developer has written a test or tests in java using the Eclipse development environment they are then saved in the class folder.  The user then opens the JRunner and starts writing JSystem scenarios and executing them by opening the JRunner and activating the "**run**" batch script.

### JRunner Environment Overview

The JRunner work environment is divided into two main modules, the scenario studio where the scenarios are built and configured and the scenario runner, where configured test scenarios are run, analyzed and published.

The scenario editor is divided into five tabs, the most important of which is the "**Tree Tab**" that display the list of tests as they were written in java code adhering to the java hierarchical layout convention. These tests are dived into classes and function methods that appear with check boxes alongside them. To create a new scenario the user simply checks the required method or methods, clicks on the [[images/JSystemAutomationFrameworkFunctionality/img6.png]] "**Add to Test Scenario**" button and the methods are added to the scenario runner pane.

The user can now run the test scenario by pressing the [[images/JSystemAutomationFrameworkFunctionality/img0.png]] "**play button**", JSystem then signals the SUT and performs the test method functions that have been imported into the scenario runner from the scenario editor.




## General Operations

This section describes JRunner operations that are common to the JRunner module and to the scenario studio module.

### Switch Project

In order to change the automation project that appears in the JRunner, select the "**Switch Project**" option from the "**File**" menu.


[[images/JSystemAutomationFrameworkFunctionality/img63.jpeg]]

Once the selection has been made, the "**Select tests classes directory**" dialogue opens, browse to the classes folder of the automation project that you require and select it.

[[images/JSystemAutomationFrameworkFunctionality/img64.jpeg]]

**Note: The JRunner validates that the selected automation project includes the "SUT" package in the "tests" folder and in it at least one SUT file. If not, the user is asked to re-select the automation project folder.**

#### Refresh

After making code changes or configuration changes (by altering the jsystem.properties file), new compiled code and or configuration have to be reloaded into the JRunner. In order to reload configurations and or code press on the   [[images/JSystemAutomationFrameworkFunctionality/img65.png]] "**Refresh**" button.

[[images/JSystemAutomationFrameworkFunctionality/img66.jpeg]]

### Export Wizard

The purpose of the export wizard is to allow the user to pack and compress the automation environment after it is debugged and tested, now deploy the packed environment on a clean machine.

In order to export the automation environment select the "**Export Project**" option from the "**File**" menu, or press on the [[images/JSystemAutomationFrameworkFunctionality/img67.png]] "**Export Project**" tool bar button.

[[images/JSystemAutomationFrameworkFunctionality/img68.jpeg]]


Pressing on the Export Project button initiates a wizard. Now press the "**next**" button in order to configure the export information.

[[images/JSystemAutomationFrameworkFunctionality/img69.jpeg]]


#### Export Configuration

[[images/JSystemAutomationFrameworkFunctionality/img70.jpeg]]


By default the export wizard packs the automation project code that can be extracted on the destination machine and compiles it on the destination machine. The export wizard takes the test sources and class paths from the "**jsystem.properties"** file. In order to pack a project in a different directory path, change the "**Test location**" field.

In addition to automation project code the user can pack the following elements:

- **Export JRunner** - When selecting the "**Export JRunner**" check the JRunner packs in the export zip file. In this configuration, the destination machine does not have to assume that JRunner is installed.
- **Export Log -** When selecting this option, the internal JRunner log files are packed. This option is used for support calls.
- **Export Compiled Output –** Trigger additions of compiled code into an export package; this option is used if the destination machine does not have a java development environment installed and the source classes cannot be compiled on it.
- **Export JDK** - When selecting the "**Export JDK**" checkbox, the JRunner packs in the export zip file the JRE that the JRunner works with. This option provides that the destination machine does not have to assume that JRE is installed on it.


**Note: The path of the packed environment can be controlled by altering the "Out file" field.**

**If a folder with the name "resources" exists in the automation project the resources folder should be a sibling of the "classes" folder, it is compressed in the zip file that is created by the export wizard.**