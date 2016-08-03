#JSystem GUI
##Interface Overview
Once the developer has written a test or tests in java using the Eclipse development environment they are then saved in the classes folder, to open the files within the JSystem Automation Framework click the “Switch Project” button, then follow the directory path in order to select the tests classes directory/project folder/classes and then click the “Open” button. The tests are then opened and appear in the “Test Tree” tab in the JSystem Automation Framework. The following section describes the JSystem Automation Framework GUI interface displaying a standard test scenario setup within the interface layout.

##JSystem Automation Framework Main Application Interface
The JSystem work environment is divided into two main modules, the scenario editor where the scenarios are built and configured and the scenario JRunner, where configured test scenarios are run, analyzed and published.

[[images/jsystem GUI_1.JPG]]

##Building JSystem Scenarios
The scenario editor is divided into five tabs the most important of which is the “Tree Tab” that display the list of tests as they were written in java code adhering to the java hierarchical layout convention. These tests are dived into classes and function methods that appear with check boxes alongside them. To create a new scenario the user simply checks the required method or methods, clicks on the “Add to Test Scenario” button and the methods are added to the scenario JRunner pane.

The user can now run the test scenario by pressing the play button, JSystem then contacts the SUT and performs the test method functions that have been imported into the scenario JRunner from the scenario editor.

##Main Tool Bar Buttons
The following table describes the JSystem Application buttons and their functionality.

[[images/jsystem GUI_2.JPG]]

[[images/jsystem GUI_3.JPG]]

**Table 1: JSystem Main Interface Buttons**

###Scenario Studio Panel
In order to create a new scenario the user simply checks the required method or methods, clicks on the “**Add Test**” button and the methods are automatically added to the scenario JRunner pane.  
 
[[images/jsystem GUI_4.JPG]]

**Figure 2: Scenario Studio Panel**

The user can now run the test scenario by pressing the “**play**” button, JSystem then contacts the SUT and performs the test method functions that have been imported into the scenario runner from the scenario studio editor.

###Scenario JRunner Buttons
The following table displays the function buttons of the Scenario runner. 

[[images/jsystem GUI_5.JPG]]

**Table 2: Scenario Panel Buttons**

###Flow Control Toolbar
The purpose of flow controls is to add increased functionality to scenario test executions by adding logical programming elements such as if, else, switch case and for.

[[images/jsystem GUI_6.JPG]]

**Figure 3: Flow Control Toolbar** 

###Scenario Test Run Progress Bar
This progress bar visually displays the test runs progress position, and the amount of time remaining until the completion of all loaded tests in the Scenario JRunner. 

[[images/jsystem GUI_7.JPG]]

**Figure 4: Scenario Test Run Progress Bar**

####Scenario Runner Tree Test Icons
The icons in **Table 50** appear in the Scenario JRunner panel as the test scenario runs in a downward direction, as the test passes the item one of the following icons appears reflecting the relevant information detailed in the table below.

[[images/jsystem GUI_8.JPG]]

**Table 3: Scenario Tree Test Icons**

###Agent Toolbar
The JSystems JRunner provides the user with the ability to connect to a remote agent via the “Agent Toolbar”.

[[images/jsystem GUI_9.JPG]]

**Figure 5: Agent Toolbar**

Use the Connect to Agent button in order to connect to the remote agent address as defined in the input field.

####Recent Connections
The drop down list on the right hand side of the IP input field provides the user with the agent connection recent history. The list is saved in the jsystem.properties file.
####Agent Toolbar Icons

[[images/jsystem GUI_10.JPG]]

**Table 4: Agent Toolbar Icons**

##JSystem Main Window Tabs
The JSystem Automation Framework Test Editor panel is divided into five separate tab controls; these tabs provide the user the detailed testing configuration setup elements in an easy to understand workflow.
###Test Tree Tab
The test tree tab contains the test, fixtures and test scenarios that have already been written, and imported into the JSystem Automation Framework.

[[images/jsystem GUI_11.JPG]]

**Figure 6: Test Tree Tab ** 

####Test Tree Icons

[[images/jsystem GUI_12.JPG]]

###Reporter Tab
The Reporter tab acts as a refined progress display window, it does not display all of the log report announcements. The JReporter tab displays all the first level log title announcements that are sent to the HTML reporter, in addition to this it also indicates that the test is advancing.

[[images/jsystem GUI_13.JPG]]

**Figure 7: Reporter Tab**

####Agent Tabs
Once an agent is added to the “**Agents List**” dialog, a new sub-tab is opened for the agent in the “**Reporter**” tab. By pressing the tab, the user can see the report messages sent from the remote agent execution. The tab also shows the status of the connection to the remote agent.

[[images/jsystem GUI_14.JPG]]

**Figure 8: Agent Tab Control**

####Test Tree Tab Status Colors and Icons

[[images/jsystem GUI_15.JPG]]

**Table 6: Test Tree Status Color and Icon Definitions**

###Agent list window
The Agent list window contains the list of remote agents and is used in order to configure additional remote agents and to synchronize the remote agent with local automation project settings

[[images/jsystem GUI_16.JPG]]

**Figure 9: Agent List Window**

###Test Info Tab
The Test Info tab displays the individual test item information from each test that is selected from within the Scenario JRunner pane.

[[images/jsystem GUI_17.JPG]]

**Figure 10: Test Info Tab**

Note: This tab is tightly coupled with the test java class.

####Test Tab Information
The information displayed in the Test Info tab is divided into Name, Fixture, Fail to Fixture and the last time the test was run as well as Test documentation and User Test Documentation tabs.

**Test Documentation** – Test java doc documentation as appears in the java code written by the java programmer.

**User Test Documentation** –The User documentation is entered by the test operator enabling the user to add comments about individual tests while using the Scenario Runner.

**Parameters Table:**

[[images/jsystem GUI_18.JPG]]

**Figure 11: Test Tab Information Table**

###Fixtures Tab
The fixtures tab displays the dynamic hierarchy of the fixture elements, all the control and functionality of the fixtures is controlled and run from within the fixture tab.

[[images/jsystem GUI_19.JPG]]

**Figure 12: Fixtures Tab**

    Reference: In order to learn how to write a Fixture, refer to Writing a Fixture on page 107.

####Fixture Tab Icon
The Fixture tab contains a hierarchical tree that displays the fixtures according to their hierarchical runtime order. A fixture is equivalent to the system status that includes system configuration and their relevant configuration setup files.

[[images/jsystem GUI_20.JPG]]

**Table 7: Fixture Tab Button**

Each fixture has an order of events that is instigated when the system is setup, as well as operations performed on system

[[images/jsystem GUI_21.JPG]]

**Figure 13: Fixture Root Tree**

A fixture parent is a predefined system status object on which all subsequent fixtures are based. If the parent fixture remains undefined it reverts to its default state (root fixture).

**Root** – The Root Fixture is the built-in default fixture that is always set as the root or base fixture within the Root Fixture hierarchy.
 
###Publisher Tab
The Publisher tab displays the published results of a test after it has been run, once the refresh button has been pressed the left hand side of the tab display loads and displays the tests that have been run by JSystem Automation Framework.

[[images/jsystem GUI_22.JPG]]

**Figure 14: Publisher Tab**

The test results can be published to the reports server by pressing the “**Publish XML result**” button.

The right hand side of the Publisher tab displays the individual tests name information, the number of times the test has been run, the Execution time displaying the time taken to run the test and the current status of the test, the status of the test can be changed from pass to fail by selecting from the pull down menu and selecting either pass or fail.

By publishing the results the user can save the tests, statistics and run logs in a DB file (JSystem Automation Framework currently supports MySql) for analysis in the JReporter application.

Note: The user can revise all test statistics and data and edit the content before publishing.

####User Input
The user has the ability to input documentation data that pertains to the specific test after the run is complete. This input can be published with the test results and can be reviewed from the JReporter application.
####Publisher Information Pane
The publisher information pane shows information regarding the present test selection being executed.


Note: The status input field is the only field that the user can edit.


[[images/jsystem GUI_23.JPG]]

**Figure 15: Publisher Tab Descriptions**

###Publisher Sub Tabs
The Publisher sub-tabs detail test report information that refers to the currently selected test chosen from the test list.
####Parameters Sub-Tab

[[images/jsystem GUI_24.JPG]]

**Figure 16: Publisher Sub-Tab Parameters**

**Parameters** – Details the test parameter values at test execution.

####Documentation Sub-Tab

[[images/jsystem GUI_25.JPG]]

**Figure 17: Publisher Sub-Tab Documentation**

**Documentation** –The test documentation from java doc. The documentation can be altered if required.

####Steps Sub-Tab

The Step sub-tab shows the current test step selections reported during test execution. These steps appear in the full executive report from within the JReporter application.

[[images/jsystem GUI_26.JPG]]

**Figure 18: Publisher Sub-Tab Steps** 

**Steps** –The steps that the test printed during the test run (from the test code).

####Properties Sub-Tab
