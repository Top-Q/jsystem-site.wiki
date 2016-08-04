# JSystem Automation Framework Functionality

## 1.1 JRunner Functionality Overview

Once the developer has written a test or tests in java using the Eclipse development environment they are then saved in the class folder.  The user then opens the JRunner and starts writing JSystem scenarios and executing them by opening the JRunner and activating the &quot; **run**&quot; batch script.

### 1.1.1 JRunner Environment Overview

The JRunner work environment is divided into two main modules, the scenario studio where the scenarios are built and configured and the scenario runner, where configured test scenarios are run, analyzed and published.

The scenario editor is divided into five tabs, the most important of which is the &quot; **Tree Tab**&quot; that display the list of tests as they were written in java code adhering to the java hierarchical layout convention. These tests are dived into classes and function methods that appear with check boxes alongside them. To create a new scenario the user simply checks the required method or methods, clicks on the **IMAGE** &quot; **Add to Test Scenario**&quot; button and the methods are added to the scenario runner pane.

The user can now run the test scenario by pressing the **IMAGE** &quot;**play button**&quot;, JSystem then signals the SUT and performs the test method functions that have been imported into the scenario runner from the scenario editor.

## 1.2 Scenario Studio

JSystem scenario studio is an Ant ( [http://ant.apache.org/](http://ant.apache.org/)) script file.
When creating a new scenario, and initial ant script file is created, when performing an operation on the scenario (for example adding a test), the ant script is updated.

### 1.2.1 Managing the Scenarios Repository

The following table lists the operations for managing the scenarios repository.

| Name | Description | Button |
| --- | --- | --- |
| New Scenario | Creates a new scenario. | **IMAGE** | 
| Copy Scenario | Saves a scenario using a different name. | **IMAGE** |
| Save and Load Failed Sequence | Enables the user to create a scenario from all the tests that failed or were not activated in the last execution. | **IMAGE** |
| Select Scenario | Selects a scenario to edit and or execute. | **IMAGE** |
| Clear/Delete Scenario | Deletes current scenario and selects the &quot;default&quot; scenario. |  **IMAGE**  |

Table 1: Scenario Repository Operations

### 1.2.2 Editing a Scenario

The following table lists the operations for editing a scenario.

| Name | Description | Button |
| --- | --- | --- |
| Add item | Adds a test/scenario/fixture to the currently active scenario. |  **IMAGE** |
| Move Up Item | Moves test up in scenario order. | **IMAGE** |
| Move Down Item | Moves test down in scenario order. | **IMAGE** |
| Remove Item from Scenario | Deletes test/fixture/sub scenario from scenario. | **IMAGE** |
| Edit with spreadsheet editor | Used to convert the scenario into an excel spread sheet format and then edit it and then save it automatically returning to the JSystem interface. | **IMAGE** |
| Add Change SUT Event | This button enables the user to add and change the SUT event during the test run, changing the SUT file. | **IMAGE** |
| Add Publish Results Event | Adds an event that automatically publishes the test results to date, after the test cycle reaches it in the already running scenario. | **IMAGE** |
| View Test Code | Opens test java code in an HTML browser. | **IMAGE** |

Table 2: Editing Scenario Operations

### 1.2.3 Viewing and Editing Test Parameters

In order to edit and or view test parameter values in a scenario, either &quot; **double click**&quot; on a selected test in the scenario tree or just select the test and then select the &quot; **Test Info**&quot; tab.

The &quot; **Test Info**&quot; tab has three parts:

1. Full class name and method name.
2. Associated fixture and fail to fixture.
3. Execution time of last test activation.


 **IMAGE**

Figure 1: Viewing and Editing Parameters

The snapshot above shows the &quot; **Test Info**&quot; tab with the general information section marked with red.

Test documentation, which contains two sub-tabs:

1. **Test documentation** - Tests the &quot; **javadoc**&quot; taken from test source code.
2. **User Test Documentation** – User input and comments text box. The JRunner user can add additional saved scenario information.

The snapshot shows the &quot; **Test Info**&quot; tab with the text documentation area.

 **IMAGE**

Figure 2: Test Info Tab

**Test Parameters** - Exposing test parameters in the &quot; **Test Info**&quot; tab is performed by the java programmer that authors the test.

| **Reference: In order to understand the interaction between the test class and the parameters panel read**  **Working with Parameter Values - Reference Example**  **on page**  **7****.**
 |
| --- |

**Note: In order to edit test parameter values click on the value of the parameter and edit parameter value.**

The snapshot shows the &quot; **Test Info**&quot; tab with the text parameters.

 **IMAGE**

Figure 3: Test Info Tab General

#### 1.2.3.1Sorting Parameters

In order to sort parameters &quot; **click**&quot; on the parameters table head. When clicking on the &quot; **Name**&quot; column head for the first time, the parameters are sorted by their name in an alpha numeric descending order, when clicking the second time, parameters are sorted by their name in an alpha numeric ascending order, when clicking for the third time, the test order returns to the default order which can be defined by the &quot; **params.include**&quot; annotation.

| **Reference: For more in depth information about Multi Users go to**  **Error: Reference source not found**** on page **** Error: Reference source not found ****.**
 |
| --- |

#### 1.2.3.2Order Parameters Tabs

In order to change and correct the order of the parameters tabs, click on the &quot; **Sort Sections**&quot; button. A pop-up menu opens with two types of options:

1. **Predefined** – as defined by test author.
2. **Alphabetical** – alpha numeric sort by tab name.

#### 1.2.3.3Global Replace

In order to change the value of a parameter in several tests that belong to the same scenario, select the parent scenario of the tests, in the parameters area, the parameters appear for all the tests under the scenario.

Set the value of the parameter that requires changing, and press on the &quot; **Apply for Scenario**&quot; button.

 **IMAGE**

Figure 4: Changing Test Parameters

The snapshot shows the tests parameters area when a scenario is selected. Note that the &quot; **Apply for Scenario**&quot; becomes enabled only when value of one or more parameters is changes.

There is a possibility that the operation will affect several tests, because of this a dialog opens and asks for user approval for the operation in order to commence.

 **IMAGE**

Figure 5: Applying Scenario Settings

### 1.2.4Parameter Reference

The test parameters panel has been extended to allow setting of parameters values during runtime by reference to other JSystem components.

Parameters values can refer to:

- .RunProperties properties.
- .Summary properties.
- .Sut file.
- .Random value by range (for numerical values).
- .Random value from group.

The parameter types that can be referenced are: Strings, File, Date, Integer, Long, Float, Double. Value parameter types such as: enum, or boolean cannot have reference in them.

The general syntax for reference is: **${&lt;Type&gt;:&lt;reference&gt;}**

#### 1.2.4.1Working with Parameter Values - Reference Example

In order to work with parameters values references, perform the following:

1. Write a test with parameter.
2. In JRunner select the test and add it to the scenario.
3. Open the parameters panel of the test.
4.
4.Add a reference.

 **IMAGE**

Figure 6: Adding a Reference

1.
5.Zoom in:

 **IMAGE**

Figure 7: JSystem General Values

1. In this example we added a reference to the SUT file

At run time, before test is executed, the system will go to the SUT file, to the Xpath &quot; **device1/ip**&quot; and will replace &quot; **${sut:device1/ip}&quot;** with the value found in the SUT file.

#### 1.2.4.2RunProperties and Summary:

&quot; **RunProperties**&quot; and the &quot; **Summary**&quot; file can be accessed in the code as follows:

**RunProperties.getInstance().setRunProperty(key,value).
Summary.getInstance.setProperty(key,value).**

The values can be gathered later on by using the parameters:
**${run:&lt;key&gt;}** or **${summary:&lt;key&gt;}** accordingly.

##### 1.2.4.2.1Code Example

| 1 RunProperties.getInstance().setRunProperty(&quot;RunKey1&quot;,&quot;12&quot;).
2 Summary.getInstance.setProperty(&quot;SummaryKey1&quot;,&quot;C:\Program Files\&quot;).
3 JRunner parameter value:
4 ${run:RunKey1} and ${summary: SummaryKey1} |
| --- |

Table 3: Run Properties Code Example

#### 1.2.4.3SUT File:

The current SUT file tags can be accessed using the correct Xpath.
The syntax is **${sut:&lt;xpath&gt;}**

##### 1.2.4.3.1SUT Code Example

| 1 &lt;sut&gt;
2          &lt;device1&gt;
3           &lt; **class** &gt;sysobj.Device1&lt;/ **class** &gt;
4           &lt;password&gt;guy&lt;/password&gt;
5        &lt;/device1&gt;
6         &lt;obj&gt;enter user name&lt;/obj&gt;
7 &lt;/sut&gt; |
| --- |

Table 4: SUT Code Example

##### 1.2.4.3.2JRunner Parameter Values

  **${sut:device1/password}**

 ${sut:obj}

#### 1.2.4.4Randomization

**By Range** - (for numerical parameters only) A number can be selected randomly within a given range. Syntax: **${random:&lt;Low Value&gt;:&lt;High Value&gt;}|**

##### 1.2.4.4.1Code Example

| ${random:1:15}
${random:125.66:130.12}
 |
| --- |

Table 5: Randomization Code Example

**From Group -** (for all parameters) a value will be selected randomly from a given group. Syntax: **${random:(&lt;First Value;Second Value;Third Value…)}**

##### 1.2.4.4.2Code Example

| ${random:(1;2;12;99)}
${random:(&quot;C:/Jsystem&quot;;&quot;C:/Automation)}
 |
| --- |

Table 6: Randomization Code Example 2

### 1.2.5Scenario Parameters

The user of the JRunner can define scenario parameters similar to test parameters definitions. This feature provides JRunner users with the ability to build reusable scenarios, and equip the JRunner with advanced features a tool for high end users that are not programmers.

#### 1.2.5.1Using Scenario Parameters

The following example demonstrates a scenario that validates the device version. The name of the scenario is &quot; **validateVersion**&quot;. The scenario exposes two parameters:

1. **machineIP** – IP address of the machine which version should be validated.
2.
2. **fileToCheck** – The file on the remote machine which holds machine version.

 **IMAGE**

Figure 8: validateVersion scenario

The &quot; **validateVersion**&quot; scenario comprises of two tests, when the user selects the scenario and goes to the &quot; **Test Info**&quot; tab of the scenario there is a new tab, the &quot; **Scenario Parameters**&quot; this tab shows the parameters that the scenario exposes.

1.
1.Create another scenario – &quot; **validateSetup**&quot; that uses the &quot; **validateVersion**&quot; scenario in order to validate the version of two machines in the SUT.

 **IMAGE**

Figure 9: validateSetup scenario,

The displayed scenario uses the &quot;validateVersion&quot; scenario. By selecting the &quot;Test Info&quot; tab of an instance of the &quot;validateVersion&quot; scenario, the user can see scenario parameters and set their values.

1. In the example, set the &quot; **machineIP**&quot; of one instance to 10.0.0.1 and the second &quot; **machineIP**&quot; instance to 10.0.0.2.
2.
3.After setting the scenario parameter value apply the operation by pressing on the &quot; **Apply for Scenario**&quot; button.

 **IMAGE**

Figure 10: Applying for Scenario

**Note: The user of the &quot;validateVersion&quot; scenario does not have to understand the tests in the scenario nor the parameters that the tests extract, all that must be understood is the parameters of the scenario.**

#### 1.2.5.2Defining Scenario Parameters

Once the scenario parameters have been set they must be defined by performing the following steps:

1. Select a scenario that requires a parameter definition.
2. Assume that the name of the parameter being added is the &quot; **machineIP**&quot;.
3. Now select the test in order to apply the scenario parameter on it, and add the scenario parameter in the test parameter value in the format **${scenario:ParamName}.**


 **IMAGE**

Figure 11: Defining Parameters

1. Zoom in.


 **IMAGE**

Figure 12: Setting Values

1. Incorporating the scenario parameters in the scenario also defines the parameter.

#### 1.2.5.3Scenarios Parameters with Nested Scenarios

The behavioral characteristics of nesting several scenarios are as follows:

1. Take the &quot; **validateSetup**&quot; scenario and add it to a scenario called &quot; **setupMaster**&quot;


 **IMAGE**

Figure 13: Nested Scenario Parameters

1. When selecting one of the instances of the &quot; **validateVersion**&quot; scenario the user can see that the values that were given to the parameters in the &quot; **validateSetup**&quot; scenarios are kept.


 **IMAGE**

Figure 14: Validate Setup

1.
3.Zoom in:

 **IMAGE**

Figure 15: Scenario Parameters

1. The user can alter these values, by selecting the &quot; **validateSetup**&quot; as the root scenario; the original values of the parameters will not be changed.


#### 1.2.5.4Master Scenario

When nesting a sub scenario into a master scenario, the framework takes the default values of the scenario parameters from the higher level scenario under it, in which the user gave the parameter a value.

#### 1.2.5.5Default Parameter Values

In order to give a parameter a default value, select the scenario in which the parameter is defined, in our example, &quot; **validateVersion**&quot;, now select the scenario &quot; **Parameters**&quot; tab and provide the parameter a default value.

Now, select one of the parent scenarios, for example, &quot; **setupMaster**&quot; right click on the scenario and select &quot; **restore defaults**&quot; menu item. If the user selects one of the instances of the &quot; **validateVersion**&quot; scenarios the values of the parameters are resorted to their default values.

#### 1.2.5.6Global Replace

A checkbox has been added to the parameters panel called &quot; **Show Reference Recursively**&quot;. If it is not checked, only root tests scenario parameters will be shown. When checked, all Recursive sub tests parameters will be displayed.
When working with recursive checked, and applying a change to Scenario Parameters, all sub scenarios will be changed. This does not apply to regular parameters.

 **IMAGE**

Figure 16: Show Reference

### 1.2.6Flow Control Enabled Scenario

The &quot; **Flow Control**&quot; feature expands the capabilities of a test scenario to include a GUI based scripting mechanism and complex flow control, providing the user with the ability to monitor the test flow within a scenario.

There are three kinds of flow control types the test operator can implement into a scenario, &quot; **for**&quot;, &quot; **if**&quot;, and &quot; **switch**&quot;.

#### 1.2.6.1Enabling Flow Control

In order to activate the flow control check the &quot; **Flow Control Toolbar**&quot; item in the &quot; **View Menu**&quot; **&quot;Toolbars**&quot; &gt; &quot; **Flow Control Toolbar**&quot; as it appears in the illustration.

 **IMAGE**

Figure 17: Flow Control Menu

#### 1.2.6.2Return Parameters

**JSystem**  **Automation Framework** supports tests that include return parameters, these &quot; **return Parameters**&quot; are return to the scenario, and are used as the input for the rest of the test or scenario execution.

In order to add a return parameter the user should add the following elements to the code:

- .&quot; **import jsystem.framework.TestProperties;**&quot;
- .@TestProperties annotation for each of the tests, with a list of &quot; **returnParam**&quot; strings.
- .Setter and getter methods for each of the return parameters, starting with &quot; **set**&quot; and &quot; **get**&quot;/&quot; **is**&quot; respectively.

The following example shows a test that includes a return parameter.

| 01  **package ** com.aqua.sanity;
02
03  **import ** jsystem.framework.TestProperties;
04  **import ** com.aqua.general.JSysTestCase;
05
06  **public class ** FlowControlFunctionality  **extends ** JSysTestCase {
07      **private int ** NumberOfFiles = 42;
08      **private int ** ExpectedNumberOfFiles = 3;
09   @TestProperties(returnParam={&quot;ExpectedNumberOfFiles&quot;,&quot;NumberOfFiles&quot;})
10      **public void ** testNumberOfFiles(){
11         assertEquals(getNumberOfFiles(), getExpectedNumberOfFiles());
12     }
13
14      **public int ** getNumberOfFiles() {
15          **return ** NumberOfFiles;
16     }
17
18      **public int ** getExpectedNumberOfFiles() {
19          **return ** ExpectedNumberOfFiles;
20     }
21
22      **public void ** setExpectedNumberOfFiles( **int ** expectedNumberOfFiles) {
23         ExpectedNumberOfFiles = expectedNumberOfFiles;
24     }
25
26      **public void ** setNumberOfFiles( **int ** numberOfFiles) {
27         NumberOfFiles = numberOfFiles;
28     }
29 }
 |
| --- |

Table 7: Flow Control Code Example

#### 1.2.6.3&quot;For&quot; Flow Control

The &quot; **for**&quot; flow control - creates a test loop above the test layer, according to a list of user defined values. When pressing on the &quot; **for**&quot; button, a &quot; **For&quot;** branch is added to the scenario tree, into it the user can add tests, scenarios, and other flow control objects.

The example shows a basic scenario with a &quot; **for**&quot; loop, and a test inside it.

 **IMAGE**

Figure 18: Creating Flow Controls

1. The Flow Control Toolbar positioned at the top of the scenario panel.
2. The &quot; **For**&quot; branch inside the scenario, contained within the tests.
3. In the right side - the &quot; **list**&quot; and the &quot; **loop value**&quot; parameters that appear in the &quot; **Test Info&quot; tab,**&quot; **General**&quot; sub-tab.
4.

##### 1.2.6.3.1For Object Execution

When a scenario with a &quot; **for**&quot; object is executed, all of the tests in the loop are executed **&quot;N&quot;** times, according to the number of values in the &quot; **list**&quot; parameter, a semi-column-separated list of values.
The current value from the list is set into the &quot; **loop value**&quot; at every iteration, which can be used as a parameter inside the loop. In the example above, the test is executed 4 times, each time setting the value into ${myVar}.

**Note: In order to use the loop variable in tests inside the loop, set one of the test&#39;s parameter to be the loop variable. In the example, the value of a parameter in the loop is set to ${myVar}.**

#### 1.2.6.4&quot;If&quot; Flow Control

The &quot; **if**&quot; flow control - creates a conditional statement that changes the execution flow of the scenario. By pressing on the &quot; **if**&quot; button, a branch is added to the scenario tree, with an additional &quot; **else**&quot; branch inside it. An additional &quot; **else if**&quot; branches can be added into an &quot; **if**&quot; branch, in order to create a more complex execution flow.

1. Each &quot; **if**&quot; branch must have an &quot; **else**&quot; branch inside it, it can be empty, but cannot be deleted.
2. The &quot; **if**&quot; condition becomes useful when combined with a new &quot; **return parameters**&quot; mechanism (as described above).

For example, a scenario containing an &quot; **if**&quot; branch, one &quot; **else if**&quot;, and the &quot; **else**&quot; branch appears a follows.

 **IMAGE**

Figure 19: Adding an &quot;If&quot; Flow Control

**Important Considerations - The place of the comment is used to show the condition of each of the &quot;if&quot; objects.**

1. Each test has a list of &quot; **Return parameters**&quot; at the top of the &quot; **Test Info**&quot; tab.
2. The ability of a test to refer to a &quot; **return parameter**&quot; is performed by using **${&lt;parameter name&gt;}.**

**Note: Known limitation – The parameter name must use a capital Letter at the beginning of the word (Even when the actual parameter name uses a lower case character).**

#### 1.2.6.5&quot;Switch&quot; Flow Control

The &quot; **switch**&quot; flow control - similar to an &quot; **if**&quot;, the &quot; **switch**&quot; object can change the execution flow. By pressing on the &quot; **switch**&quot; button, a branch is added to the scenario tree, with an additional &quot; **default**&quot; branch inside it.

Additional &quot; **case**&quot; branches can be added to a &quot; **switch**&quot; branch. Each &quot; **switch**&quot; branch must have a &quot; **default**&quot; branch inside it, which can be empty, but cannot be deleted.

The example illustrates the adding of a &quot; **switch**&quot; control to a scenario.

 **IMAGE**

Figure 20: Adding a Switch Flow Control

## 1.3Working with Fixtures

Fixtures can be assigned to a test programmatically or by assigning a fixture to a scenario. In order to assign a fixture to a scenario, select the fixture in the &quot; **Test Tree&quot;** and press on the **IMAGE** &quot; **Add test to scenario**&quot; button. When assigning a fixture to a scenario, the fixture is automatically assigned to all the tests in the scenario.

**Note: Assigning a fixture to a test by assigning it to a scenario overrides programmatic assignment. Only one fixture can be assigned to a scenario. Unlike tests, fixtures do not support parameterization.**

### 1.3.1Working with Sub-Scenarios

When using the scenario studio the user can build a compound scenario. To add a sub-scenario to the root scenario or to one of the sub scenarios of the root scenario perform the following steps:

1. Select the test in the scenario after which the sub scenario will be added.
2. Select the scenario you want to add in the &quot; **Test Tree**&quot;.
3. Press on the &quot; **Add test to scenario**&quot; button.

#### 1.3.1.1Working with Multiple Instances of a Sub Scenario

A scenario can be added several times as a sub-scenario. When editing a sub scenario note the following:

1. Changing the test order or removing or add tests to scenario the changes made to the sub scenario will affect all sub scenario instances.
2. Editing test parameters, changes will affect only the sub scenario instance that is working on.
3. Changing user documentation, meaningful name and or comment of a sub scenario only affects the instance that is being working on.

### 1.3.2SUT Editor

Before running a scenario in a new environment, the SUT file for the specific environment has to be selected, or adjustments to an already existing SUT file must be made.

| **Reference: For more information about SUT configuration refer to**  **Error: Reference source not found**  **on page**  **Error: Reference source not found****.**
 |
| --- |

#### 1.3.2.1Changing SUT File

The list menu of all the SUT files that were written by the authors of the automation project can be seen in the SUT drop down list. In order to change SUT files, select the new SUT file from the drop down list.

 **IMAGE**

Figure 21: Changing SUT File Settings

#### 1.3.2.2Editing SUT File

To edit the SUT file, press on the &quot; **Edit Sut**&quot; button.

 **IMAGE**

Figure 22: Editing SUT Files

When pressing on the button the default editor opens.

 **IMAGE**

Figure 23: Default Editor

### 1.3.3Changing the Default SUT Editor

In order to change the default SUT editor set the property &quot; **xml.editor**&quot; in the &quot; **jsystem.properties**&quot; file. The property should be set with a path to the editor that is identifiable by the operating system.

For example xml.editor= C:\\Program Files\\Vim\\vim71\\gvim.exe

#### 1.3.3.1Developing a New SUT Editor

In order to implement a new SUT editor, write a java class that implements the &quot; **jsystem.framework.sut.SutEditor**&quot; interface and sets the &quot; **sut.editor**&quot; property with full class name.
For example: &quot; **sut.editor= jsystem.treeui.suteditor.TabbedSutXmlEditor**&quot;

In order to view an example of a custom SUT editor, go to the tabbed SUT editor:
&quot; **jsystem.treeui.suteditorTabbedSutXmlEditor**&quot;

## 1.4Tabbed SUT Editor

The tabbed SUT editor is a customizable editor, in which the programmer can control the properties that are exposed to the JRunner user.

 **IMAGE**

Figure 24: Tabbed SUT Editor

When working with the tabbed SUT editor, each system object has its own tab, the user can edit only the SUT entries that the SUT author has decided to expose. In addition to each entry the author can add a description that explains the purpose of each entry.

### 1.4.1Configuring JRunner to Work with Tabbed SUT Editor

JRunner automatically identifies when a SUT file can be opened with the tabbed SUT editor. In order to signal the JRunner to open the SUT file with the tabbed SUT editor add the property **edit= &quot;enable&quot;** to the entries that require exposing to the user. The JRunner identifies edit=&quot;enable&quot; and automatically opens the SUT file with the tabbed SUT editor.

The tabbed SUT editor automatically configures the correct dialog dimensions; in order to override the default settings, go to the control dialog settings to affect size use the width and height properties.

#### 1.4.1.1Code Example

| 1 &lt;sut width=&quot;320&quot; height=&quot;350&quot;&gt;
2     &lt;station&gt;
3       &lt; **class** &gt;com.aqua.sysobj.conn.WindowsDefaultCliConnection&lt;/ **class** &gt;
4       &lt;user1 edit=&quot;enable&quot; description=&quot;telnet user name&quot;&gt;        5                        simpleuser&lt;/user1&gt;
6 &lt;/station&gt;
7 &lt;/sut&gt; |
| --- |

Table 8: Configuring JRunner SUT Code Example

### 1.4.2System Object Browser

The purpose of the System Object browser feature is to allow the JRunner user (not a Java programmer) to implement scenarios without having to write JSystem tests.

Using Java introspection the System Object browser generates tests that expose System Object functionality, once the tests are generated, the user can select these tests and compose a scenario from these tests.

When working with the System Object browser it is assumed that system objects that define the model of the SUT are written correctly and work well.

#### 1.4.2.1Activating the System Object Browser

1. Press on the &quot; **System Object Browser**&quot; button.


 **IMAGE**
**Figure**  **25**** : System Object Browser**

1.
2.The system object browser dialog will open with a list of all the system objects which are defined in the current SUT.

 **IMAGE**

**Figure**  **26**** : System Object Browser Selection**

1. Select the system object for the JRunner test generation from the drop down menu.

Once the system object is selected, the JRunner starts the introspection process.

During the process a progress dialog appears.

 **IMAGE**

Figure 27: SUT Progress Bar

1.
6.Once the process is complete, a new &quot; **autogen**&quot; package appears, under it, are sub packages with system object name.

 **IMAGE**

Figure 28: New Package Autogen

The system object browser generates a test method for each public method the system object exposes.

1. Now select the tests and build the scenario.

#### 1.4.2.3System Object Browser Generated Code

In many cases once the code has been generated, manual changes need to be made to the code, in addition the system object might change and the auto-generation might be re-activated. In order to avoid conflicts between auto generated code and manually written code, the System Object Browser module generated two classes for each system object:

1. Abstract base class that includes all the tests and class members.

**Note: The documentation from the system object is imported to the test class. This class should not be altered by the user manually.**
2. Concrete class that extends the base class. By default the concrete class is empty.  Manual changes that need to be made should be directly made on this class.
3. When the system object is changed by the developer and the classes are regenerated, only the base class is overridden, by the JRunner, the extending class is not altered.

## 1.5JRunner

The JRunner is the second module in JSystem; this is the module that is responsible for executing the scenario, helping the user to follow the execution, and at the end of the execution, helping the user to analyze the results.

### 1.5.1Scenario Execution

The following section contains a list of scenario execution operations with a short technical description of each operation.

#### 1.5.1.1Run

In order to run a scenario, press on the run button, or activate the play menu item (Execution ? Run).


 **IMAGE**

Figure 29: Scenario Run Button

When run is activated, a new JVM for scenario is spawned from JRunner JVM. The new JVM activates an ANT interpreter which executes the scenario script.

#### 1.5.1.2Stop

In order to stop scenario execution, press on the stop button, or activate the stop menu item (Execution ? Stop).


 **IMAGE**

Figure 30: Scenario Stop Button

##### 1.5.1.2.1The Stop Operation

When the stop operation is activated the remote JVM that executes the scenario is signaled to stop and terminate. Termination is immediate, the tear down method of the currently active test is not executed and system objects are not signaled to release resources.

#### 1.5.1.3Pause

In order to pause the scenario execution, press on the pause button, or activate the pause menu item (Execution ? Pause).


 **IMAGE**

Figure 31: Scenario Pause Button

When the pause operation is activated a pause signal is sent to the remote scenario execution JVM, and scenario execution is paused.

In order to implement the pause functionality, the framework uses the reporter service. When the pause signal arrives to the remote tests JVM, a flag is raised, the next time a report message is logged, the reporter identifies that the pause flag is up, and goes over all the system object in the framework repository and signals them to pause by activating their &quot;**pause()**&quot; and enter the execution thread to the &quot; **wait**&quot; state.

When the run button is pressed again, the remote test JVM receives the run signal, the **&quot;resume()&quot;** method of all system objects in the system is invoked and the execution thread is resumed.

#### 1.5.1.4Freeze on Fail

In order to signal the JRunner to freeze the execution on test failure, check the &quot; **Freeze on fail**&quot; check box:

 **IMAGE**

Figure 32: Freeze on Fail

When a test fails a dialog opens and the JRunner waits for user input to continue execution.

 **IMAGE**

Figure 33: Freeze Exception Dialog

### 1.5.2Fixtures

The JRunner module in JSystem, allows the user to track fixture navigation during scenario execution, and to manually trigger the navigation to fixtures.

In order to track fixture navigation during scenario execution, select the fixtures tab.

 **IMAGE**

Figure 34: Fixture Services

The Fixtures tab in the JRunner displays the fixtures that are defined in the system and their resulting hierarchical structure.

 **IMAGE**

Figure 35: JRunner Fixture View

During the execution of a scenario, the JRunner graphically navigates down the fixtures tree inside the fixtures tab. The current fixture is highlighted in blue.

#### 1.5.2.1Manual Navigation to a Fixture

In order to manually navigate to a fixture press the **IMAGE** &quot; **Go to**&quot; button.

To navigate through &quot; **failTearDown**&quot; methods, press the **IMAGE** &quot; **Fail to**&quot; method as appears in the JRunner image.

#### 1.5.2.2Setting the Current Fixture without Navigation

In order to manually set the current fixture without having to navigate to it, select the fixture and press the **IMAGE** &quot; **set current**&quot; button.

### 1.5.3Analyzing an Execution with the JRunner Log

During scenario execution, report events are sent to the JRunner by the reporter service.  The user can follow the progress of scenario execution by tracking the content in the &quot; **Reporter**&quot; tab, or see a full execution log by opening the JRunner log.

| **Reference: For more information regarding the JReporter service refer to**  **Error: Reference source not found**  **on page**  **Error: Reference source not found****.**
 |
| --- |

#### 1.5.3.1Reporter Tab

In order to view the execution progress, select the &quot; **Reporter**&quot; tab.

 **IMAGE**

Figure 36: Reporter Tab Progress

The JReporter table shows the following information:

1. Test documentation
2. Test parameters
3. Test start &amp; end time
4. Title of log message + message status.

#### 1.5.3.2JRunner Log

In order to see the full execution log press on the &quot; **Log**&quot; button or go to View?Log

 **IMAGE**

Figure 37: JRunner Log

The default browser is opened in the HTML JReporter default.html page.

 **IMAGE**

Figure 38: JSystem Summary Report

The output of the JSystem&#39;s HTML JReporter is inspired by the JUnit report.

The index page is divided to three sections:

1. The top left region of the user interface shows a summary of the tests by java package.
2. Beneath it on the left hand side is a list of all tests, together with their status.
3. On the right side the user can see summary of scenario execution.

The log pages can be found under &quot; **runner path**** ? ****log**** ? ****current**&quot;. In order to configure the HTML reporter folder update the property &quot; **htmlReportDir**&quot; directory in the JSystem properties file, as appears in the example &quot; **c:\\jsystemLog**&quot;.

**Note: The &quot;current&quot; property is automatically appended to the path.**

When selecting a test from the list, the test log is shown on the right hand side of the HTML browser.

 **IMAGE**

Figure 39: JSystem Reporter Drill Down

#### 1.5.3.3Init Reports

When running the same scenario or different scenarios consecutively the log information is accumulated. In order to reset the log information press &quot; **Tools**** ? ****Init Reporters**&quot;. When doing so, the &quot; **Reporter**&quot; tab is cleared and the HTML JReporter is also reset.

#### 1.5.3.4Log Backup

Whenever the log is reset, or the JRunner is closed, the log is automatically backed up. The backup is performed by zipping current folder and copying the zip to log/old. In order to configure the backup folder set the property to &quot; **html.dir.old**&quot; in the &quot; **jsystem.properties**&quot; file. During the development of the automation project most of the scenario executions are meaningful and do not need to be backed up. In order to disable the &quot; **log backup**&quot;, set the property to &quot; **html.zip.disable**&quot; and the &quot; **jsystem.properties**&quot; to &quot; **true**&quot;

#### 1.5.3.5Additional Reporter Configuration

1. **Disable Logger** – In order to disable the logger set the property &quot; **logger**&quot; in &quot; **jsystem.properties**&quot; to &quot; **false&quot;**.
2. **Controlling Browser** – In order to configure the browser that the JRunner uses to display the HTML reporter set the property &quot; **browser**&quot; in the &quot; **jsystem.properties**&quot; file.

**Note: The browser properties work only on Linux machines**.

### 1.5.4JAR List

In order to see the list of &quot; **library jars**&quot; that the JRunner uses, their order and version use the JAR List dialog. Tools?Show library jars.

In order to open the &quot; **JAR List**&quot; dialog select from the tools menu: Tools?Show Jars List.

 **IMAGE**

Figure 40: JAR List

The dialog shows a table of all the jars that JRunner uses in the class patch. By default the dialog shows the jars in their &quot; **classpath**&quot; order. The table displays the name of the jar, full path in file system and jar version.

#### 1.5.4.1Finding a Jar

In order to find a specific jar in the jars list, enter the &quot; **jar name**&quot; (or part of the name) in the find jar text input field and then press on the &quot; **Find Jars**&quot; button.

 **IMAGE**

Figure 41: Finding JAR

**Note: Matching jars are moved to the top of the list and marked in bold.**

 **IMAGE**

Figure 42: Matching JAR&#39;s

Another method can be used in order to find jars in the list, by sorting the list.
In order to sort the list, press on the &quot; **Sort Jars**&quot; button. To the right of the button the jars order results can be viewed in the text field.

 **IMAGE**

Figure 43: Sorting JAR Lists

### 1.5.5JSystem Properties Dialog

The JSystem &quot; **Properties Dialog**&quot; enables the user to configure the JSystem JRunner preferences.

 **IMAGE**

 Figure 44: JSystem Properties Dialog

### 1.5.6Using the JSystem Properties Dialog

In order to open the JSystem properties dialog from the JRunner, go to Tools --&gt; JSystem Properties Dialog:

#### 1.5.6.1 JSystem Properties Table

- . **Property** - The property name (Taken from the Framework Option Enum)
- . **Description** - A text field describe shortly the current property
- . **Value** - An editable field allow the user to edit the property value.

     Each property has its own editor make it easy to use for the user.

     In general there are 3 different types of editors:

- . **List box** - Enable the user to choose the desired value from a list of options.


 **IMAGE**

 Figure 45: Properties Dialog Runner Tab

- . **Text field** - To allow the user to type in the desired value


 **IMAGE**

 Figure 46: Properties Dialog, Setting the Parameters

- . **File Chooser** – In order to allow the user to browse and select files or directories.


 **IMAGE**

 Figure 47: Properties Dialog - Selecting a File

- . **Default Value** - This field present the default value for the current property.

     The default value is used in the following cases:

- .When the value field is empty.
- .When the user press &quot; **Restore System Default**&quot;.
- . **Long Description** - A detailed description of the current property.

The long description provides an in-depth description of the selected property, usage, purpose, including examples if needed and a detailed explanation of the value options.

### 1.5.7Operations

The JSystem properties dialog supports the following operations:

**Save** - Save all changes, and close the dialog.

The properties are saved into a properties file named &quot; **jsystem.properties&quot;**&quot;(In the JRunner installation folder).

Not all of the properties presented in the dialog are saved into the file, only properties that have been change. Some of the properties changes do not take effect until the JRunner is restarted.

When the user presses the &quot; **save**&quot; button, JSystem performs an automatic check in order to see if properties have been changed that require a JRunner restart. In the case of a restart, a pop up message is displayed to notify the user that some of the changes will not take effect until the JRunner is restarted. The user then can choose whether a restart of the JRunner is required immediately, or if can wait until a later time.

**Restore Defaults** - This operation will restore all of the default properties.

The &quot; **default properties**&quot; refers to all of the properties saved into &quot; **jsystem.properties&quot;** file under the installation JRunner directory.

In the event that the user chooses to restore the defaults, the &quot; **jsystem.properties&quot;** file will be deleted from the system file and will be recreated during the JRunner reload, with the system default values.

**Note: By reopening the &quot;jsystem.properties&quot; file, most of the properties will not appear in the file, because only the properties that are change are saved into the new file.**

**Cancel** - Will discard all changes and close the dialog.



## 1.6General Operations

This section describes JRunner operations that are common to the JRunner module and to the scenario studio module.

### 1.6.1Switch Project

In order to change the automation project that appears in the JRunner, select the &quot; **Switch Project**&quot; option from the &quot; **File**&quot; menu.


 **IMAGE**

Figure 48: Switching Projects

Once the selection has been made, the &quot; **Select tests classes directory**&quot; dialogue opens, browse to the classes folder of the automation project that you require and select it.

 **IMAGE**

Figure 49: Selecting Test Class Directory

**Note: The JRunner validates that the selected automation project includes the &quot;SUT&quot; package in the &quot;tests&quot; folder and in it at least one SUT file. If not, the user is asked to re-select the automation project folder.**

#### 1.6.1.1Refresh

After making code changes or configuration changes (by altering the jsystem.properties file), new compiled code and or configuration have to be reloaded into the JRunner. In order to reload configurations and or code press on the   **IMAGE** &quot; **Refresh**&quot; button.

 **IMAGE**

Figure 50: Refreshing a Project

### 1.6.2Export Wizard

The purpose of the export wizard is to allow the user to pack and compress the automation environment after it is debugged and tested, now deploy the packed environment on a clean machine.

In order to export the automation environment select the &quot; **Export Project**&quot; option from the &quot; **File**&quot; menu, or press on the **IMAGE** &quot; **Export Project**&quot; tool bar button.

 **IMAGE**

Figure 51: JSystem Report Wizard

Pressing on the Export Project button initiates a wizard. Now press the &quot; **next**&quot; button in order to configure the export information.

 **IMAGE**

Figure 52: First Export Wizard Window

#### 1.6.2.1 Export Configuration

 **IMAGE**

Figure 53: Export Configuration Wizard

By default the export wizard packs the automation project code that can be extracted on the destination machine and compiles it on the destination machine. The export wizard takes the test sources and class paths from the &quot; **jsystem.properties&quot;** file. In order to pack a project in a different directory path, change the &quot; **Test location**&quot; field.

In addition to automation project code the user can pack the following elements:

- . **Export JRunner** - When selecting the &quot; **Export JRunner**&quot; check the JRunner packs in the export zip file. In this configuration, the destination machine does not have to assume that JRunner is installed.
- . **Export Log -** When selecting this option, the internal JRunner log files are packed. This option is used for support calls.
- . **Export Compiled Output –** Trigger additions of compiled code into an export package; this option is used if the destination machine does not have a java development environment installed and the source classes cannot be compiled on it.
- . **Export JDK** - When selecting the &quot; **Export JDK**&quot; checkbox, the JRunner packs in the export zip file the JRE that the JRunner works with. This option provides that the destination machine does not have to assume that JRE is installed on it.


**Note: The path of the packed environment can be controlled by altering the &quot;Out file&quot; field.**

**If a folder with the name &quot;resources&quot; exists in the automation project the resources folder should be a sibling of the &quot;classes&quot; folder, it is compressed in the zip file that is created by the export wizard.**