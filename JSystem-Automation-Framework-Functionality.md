#JRunner Functionality Overview
Once the developer has written a test or tests in java using the Eclipse development environment they are then saved in the class folder. The user then opens the JRunner and starts writing JSystem scenarios and executing them by opening the JRunner and activating the “**run**” batch script.

##JRunner Environment Overview
The JRunner work environment is divided into two main modules, the scenario studio where the scenarios are built and configured and the scenario runner, where configured test scenarios are run, analyzed and published.
The scenario editor is divided into five tabs, the most important of which is the “Tree Tab” that display the list of tests as they were written in java code adhering to the java hierarchical layout convention. These tests are dived into classes and function methods that appear with check boxes alongside them. To create a new scenario the user simply checks the required method or methods, clicks on the “**Add to Test Scenario**” button and the methods are added to the scenario runner pane.
The user can now run the test scenario by pressing the “**play button**”, JSystem then signals the SUT and performs the test method functions that have been imported into the scenario runner from the scenario editor.

##Scenario Studio
JSystem scenario studio is an Ant (http://ant.apache.org/) script file.
When creating a new scenario, and initial ant script file is created, when performing an operation on the scenario (for example adding a test), the ant script is updated.

###Managing the Scenarios Repository
The following table lists the operations for managing the scenarios repository.

[[images/Jsystem_functionality_1.JPG]]

**Table 1: Scenario Repository Operations**

###Editing a Scenario
The following table lists the operations for editing a scenario.

[[images/Jsystem_functionality_2.JPG]]

**Table 2: Editing Scenario Operations**

##Viewing and Editing Test Parameters
In order to edit and or view test parameter values in a scenario, either “double click”on a selected test in the scenario tree or just select the test and then select the “Test Info”tab. The “Test Info” tab has three parts:
1. Full class name and method name.
2. Associated fixture and fail to fixture.
3. Execution time of last test activation.

[[images/Jsystem_functionality_3.JPG]]

**Figure 1: Viewing and Editing Parameters**

The snapshot above shows the “Test Info” tab with the general information section marked with red. Test documentation, which contains two sub-tabs: 
1. **Test documentation** - Tests the “javadoc” taken from test source code. 
2. **User Test Documentation** – User input and comments text box. The JRunner user can add additional saved scenario information.  The snapshot shows the “Test Info” tab with the text documentation area.