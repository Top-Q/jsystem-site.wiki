# Multi-User Support
One of the most important and unique features of the JSystem Automation Platform environment is the fact that it is an automation framework providing service solutions for a varied range of users.

The first type of user is the java developer who builds the system objects and writes java tests. The second type of user is the experienced QA engineer, familiar with the system under test (SUT) but with limited or no knowledge in java programming. This user can take the building blocks that were written by the programmer and build complex scenarios.

The test author has control over the user’s JRunner experience by authoring the scenarios. This is achieved by exposing tests parameters in the JRunner and controlling how they are grouped in tabs, how they are controlled and their order in the list. The test author has the ability to enable and or disable parameters by editing them.

The following section discusses how the tests author implements enhancements and additional capabilities to the scenarios editor.

## Defining Test Parameters
The test parameters are “test class members”; In order to expose the test parameters to the JSystem runner, each parameter should have a setter and getter method

*Code Example*

~~~~~ JAVA
package com.aqua.services.multiuser;

import junit.framework.SystemTestCase4;

import org.junit.Test;

/**
 * Test parameters simple example.
 */
public class TestParametersExample extends SystemTestCase4 {

	private String pingDestination;
	private int packetSize;

	@Test
	public void testPing() throws Exception {
		report.report("Test ping");
	}

	public String getPingDestination() {
		return pingDestination;
	}

	/**
	 * Destination of ping operation.
	 */
	public void setPingDestination(String pingDestination) {
		this.pingDestination = pingDestination;
	}

	public int getPacketSize() {
		return packetSize;
	}

	/**
	 * Size of packet which will be sent in ping message.
	 */
	public void setPacketSize(int packetSize) {
		this.packetSize = packetSize;
	}
}

~~~~~

## JSystem JRunner GUI Representation
The **“Defining Test Parameters”** code example, as it appears in the JSystem JRunner.

[[images/clip_image00241.jpg]]

The screen shot shows the default scenario setting in the left-hand scenarios panel of the JRunner, the **“default”** scenario contains one test, a **“pingTest”**.
In order to access the test details **“double click”** on the test, the “Test Info” tab becomes active and appears in the forefront within the JRunner.
The parameters panel appears within the **“Test Info”** tab and in it the two parameters that we have defined in our test are visible.
 
## Test Parameters Types
JSystem supports the following test parameter types:
* Primitive
* Close Lists
* java.util.File
* java.util.Date
* Java Beans

### Primitives
**JSystem Supported Primitives** – float, double, long, int,  Boolean, String.

### Predefined List of Values
JSystem supports a **“Predefined List of Values”** for parameters in following two ways:
* By defining parameter type to be an enum.
* By defining parameter type to be String and adding the method public String[] getParamNameOptions(){..} were ParamName is the name of the parameter.

*List Parameters Code Example*

~~~~ JAVA
package com.aqua.services.multiuser;
import org.junit.Test;

import junit.framework.SystemTestCase4;
/**
* Test list parameters example.
*/
public class TestListParametersExample extends SystemTestCase4 {
	enum PacketSize {
		SMALL,
		MEDIUM,
		BIG;
	}
	private String pingDestination;
	private PacketSize packetSize;
	@Test
	public void testPingWithLists() throws Exception{
		report.report("Test ping");
	}
	public String getPingDestination() {
		return pingDestination;
	}
	public String[] getPingDestinationOptions(){
		return new String[]{"127.0.0.1","localhost"};
	}
	public void setPingDestination(String pingDestination) {
		this.pingDestination = pingDestination;
	}
	public PacketSize getPacketSize() {
		return packetSize;
	}
	public void setPacketSize(PacketSize packetSize) {
		this.packetSize = packetSize;
	}
}

~~~~
The **“PingDestination”** parameters value is visualized as a drop down list. The list values that are returned by the method are **“getPingDestinationOptions()”**.

[[images/clip_image00441.jpg]]
 
The **“PackectSize”** parameter value is also visualized as a drop down list, the list contains the values of the **“PacketSize enum”** type.

### Supported Objects
In addition to primitives and lists, JSystem supports **“java.io.File”** types and **“java.util.Date”** objects.

### Supported Objects Code Example
The code example shows a test with test parameters of type **“java.io.File”** and **“java.util.Date”**
package com.aqua.services.multiuser;

~~~~~ JAVA
import java.io.File;
import java.util.Date;

import org.junit.Test;

import junit.framework.SystemTestCase4;

/**
*/
public class TestAdvancedParametersExample extends SystemTestCase4 {
	private File folder;
	private Date createTime;

	@Test
	public void testVerifyFolderCreateTime() throws Exception {
		report.report("Test ping");
	}

	public File getFolder() {
		return folder;
	}

	public void setFolder(File folder) {
		this.folder = folder;
	}

	public Date getCreateTime() {
		return createTime;
	}

	public void setCreateTime(Date createTime) {
		this.createTime = createTime;
	}
}
~~~~~

## JSystem JRunner GUI Representation
When editing File parameter values a button appears on the right of the value list called the **“Parameter File Browser”** button.

[[images/clip_image00641.jpg]]

By pressing the value **“Parameter File Browser”** in the **“Test Info”** tab a file browser is opened.

[[images/clip_image00841.jpg]]

When editing **“CreateTime”** parameter values the **“Parameter File Browser”** button appears on the right of the value list.

[[images/clip_image01042.jpg]]

 
In order to open the **“Date Editor”**, press the **“Parameter File Browser”** button.

[[images/clip_image0114.jpg]]

 
## Grouping Parameters in Tabs
As the previous example shows, by default test parameters are shown in the **“General”** tab. When there are a large number of parameters, displaying all of the parameters in one tab becomes cumbersome.

The **“@ParameterProperties”** annotation allows the test author to group parameters in multiple tabs.

In order to group parameters together add the  **”@ParameterProperties”** annotation to the parameter setter, add the key **“section”** and define the section name as the value.

## Grouping Parameters in Tabs Code Example
The code below shows a test in which test parameters are grouped into two tabs **“Ping Configuration”** and **“Ping Destination”**.

~~~~~JAVA
package com.aqua.services.multiuser;

import org.junit.Test;

import jsystem.framework.ParameterProperties;
import junit.framework.SystemTestCase4;

/**
 * Test parameters simple example.
 */
public class TestParametersWithSectionExample extends SystemTestCase4 {
	private String pingDestination;
	private int packetSize;

	@Test
	public void testPing() throws Exception {
		report.report("Test ping");
	}

	public String getPingDestination() {
		return pingDestination;
	}

	@ParameterProperties(description = "Destination of ping operation", section = "Ping Destination")
	public void setPingDestination(String pingDestination) {
		this.pingDestination = pingDestination;
	}

	public int getPacketSize() {
		return packetSize;
	}

	@ParameterProperties(description = "Size of packet which will be sent in ping message", section = "Ping Configuration")
	public void setPacketSize(int packetSize) {
		this.packetSize = packetSize;
	}
}
~~~~~

**Note:** You can also use the @ParameterProperties to define description to the parameter that will be shown in the JSystem runner

## JSystem JRunner GUI Representation

[[images/clip_image0134.jpg]]

As can be seen, the **“General”** tab was replaced with two new tabs:
* The **“Ping Configuration”** tab that contains the PacketSize parameter.
* The **“Ping Destination”** tab that contains the Ping Destination parameter.

## Ordering Tabs
In order to control the order of the tabs in the parameters panel add the method:

### Ordering Tabs Code Example
The code shows an example implementation of the method **“sectionOrder”** which signals the JRunner the order of parameters tabs.

~~~~~JAVA
public String[] sectionOrder() {
	return new String[]{"Tab1","Tab2”};
}
~~~~~

## Test and Parameters Annotations
Jsystem provides an extended **“TestProperties”** annotation called the **“ParameterProperties”** annotation. This annotation replaces the old **“javadoc”** annotations used until the release of JSystem 5.1, such as **“params.include”**, **“params.exclude”** and section.

### Annotations Usage

An annotation should be written just above the method it relates to, if there is also a **“javadoc”** for the method it should be between them. For example,

~~~~JAVA
/**
* Test the parameters feature
*
*/
@TestProperties(name = "check that one parameter is visible")
   public void testOneParamAndGibrish(){
        report.report("report something");
   }
~~~~~

**Note:** all annotation fields can be written in any order, comma separated.
 
*Code Example*

~~~~JAVA
@TestProperties(name = "check that one parameter is visible", paramsInclude={"intValue"})
public void testOneParamAndGibrish(){
     report.report("report something");
}
~~~~~

## @TestProperties Annotation
*TestProperties* annotation is added before a test method and supports the following fields.
* **name** – a meaningful test name, displayed on the Scenario tree and in the html logs. String.
group - used for filtering tests in the JRunner and String array.
* **returnParam** – used to define return parameters used by the flow control and String array.
* **paramsInclude** – defines which test parameters are visible in the JRunner GUI for the test method. (An empty string means “reveal no parameters“). String array.
* **paramsExclude** - defines which test parameters are not visible in the JRunner GUI for the test method. (An empty string means “reveal all parameters“). String array. 

**Note:** “paramsInclude” has priority and overrides “paramsExclude”. 
**Note:** The correct syntax for an empty parameters list is “paramsInclude={“”}” and not “paramsInclude={}”. The same is true for “paramsExclude”.
 
*@TestProperties Annotation Code Example*

~~~~~JAVA
/**
* Test the parameters feature
*/
@TestProperties(paramsInclude = {"intParam","stringParam"})
public void testEmptyInclude(){
     report.report("intParam = "+intParam);
}
~~~~~

## @ParameterProperties Annotation
The **“ParameterProperties”** annotation is added before a parameter setter and supports the following fields:
* **section** – defines the tab that the parameter belongs in the JRunner parameters – panel.
* **description** – a short description for the parameter, appears in the parameters – panel

*@ParameterProperties Annotation Code Example*

Parameter properties code example in JSystem version 5.1 and up.

~~~~~JAVA
@ParameterProperties(section="MySection",
description=" the user name for the DB")
public void setStringParam(String stringParam) {
      this.stringParam = stringParam;
}
~~~~~
 
## Test Annotations
Tests annotations provide the JRunner additional information about how to present test metadata.
Filtering and Ordering Parameters
A typical test class includes a series of test methods; each method uses a subset of test class members. In order for the test to signal the JRunner, the required parameter for the test is should be defined in the **“@TestProperties“** annotation as value for the **“paramsInclude”** key.

*Filtering and Ordering Code Example*

~~~~~JAVA
package com.aqua.services.multiuser;

import java.io.File;

import org.junit.Test;

import jsystem.framework.ParameterProperties;
import jsystem.framework.TestProperties;
import junit.framework.SystemTestCase4;

/**
 * Params include example
 */
public class TestParamsIncludeExample extends SystemTestCase4 {
	private String pingDestination;
	private int packetSize;
	private File folder;

	@Test
	@TestProperties(paramsInclude = { "pingDestination", "packetSize" })
	public void testPing() throws Exception {
		report.report("Test ping");
	}

	@Test
	@TestProperties(paramsInclude = { "folder" })
	public void testCompareFolder() throws Exception {
		report.report("Test compare folder");
	}

	public String getPingDestination() {
		return pingDestination;
	}

	@ParameterProperties(description = "Destination of ping operation")
	public void setPingDestination(String pingDestination) {
		this.pingDestination = pingDestination;
	}

	public int getPacketSize() {
		return packetSize;
	}

	@ParameterProperties(description = "Size of packet which will be sent in ping message.")
	public void setPacketSize(int packetSize) {
		this.packetSize = packetSize;
	}

	public File getFolder() {
		return folder;
	}

	public void setFolder(File folder) {
		this.folder = folder;
	}
}
~~~~~

## JRunner Filtering and Ordering Example
Under the **“General”** tab, the two items in the **“Name”** column that appear are the, **“Ping Destination”** and **“Packet Size”** string items that were **“included”** in the previous code example.

[[images/clip_image01542.jpg]]

**Note:** The parameter folder does not appear in the test parameters list.

## Compare Folder Test in JRunner

[[images/clip_image01742.jpg]]

**Note:** In the above screenshot, only the **“parameter”** folder appears in the list of test parameters.

Instead of the **“paramsInclude”** key the test author can use the **“paramsExclude”** key that instructs the JRunner which parameters to exclude from parameters list.

**Note:** If both annotations are used the “paramsInclude” is ignored.

## Test Description
As illustrated in the previous examples the tests appear in the scenario with the **“class name”** and **“method name”**.

In certain cases there is a requirement for the scenario to be more descriptive. This can be achieved by implementing the **“@TestProperties”** annotation.

*Code Example*

~~~~~JAVA
package com.aqua.services.multiuser;

import jsystem.framework.ParameterProperties;
import jsystem.framework.TestProperties;
import junit.framework.SystemTestCase4;

import org.junit.Test;

/**
 * TestProperties annotation example.
 */
public class TestPropertiesAnnotationExample extends SystemTestCase4 {
	private String pingDestination;
	private int packetSize;

	@Test
	@TestProperties(name = "Pings to destination ${pingDestination}", paramsInclude = {
			"pingDestination", "packetSize" })
	public void testPing() throws Exception {
		report.report("Test ping");
	}

	public String getPingDestination() {
		return pingDestination;
	}

	@ParameterProperties(description = "Destination of ping operation")
	public void setPingDestination(String pingDestination) {
		this.pingDestination = pingDestination;
	}

	public int getPacketSize() {
		return packetSize;
	}

	@ParameterProperties(description = "Size of packet which will be sent in ping message")
	public void setPacketSize(int packetSize) {
		this.packetSize = packetSize;
	}
}
~~~~~

## JRunner GUI Representation
The scenario panel on the left shows the scenario tree, the test does not appear with its **“class name”** and **“method name”**, the description of the test appears as written by the test author.

[[images/clip_image01942.jpg]]

**Note:** If the user changes the ping destination IP and refreshes the JRunner, test description in the scenario will also refresh itself.

## Advanced Test Parameter Customization
The test author can manipulate the parameters panel dynamically. The dynamic controls include:
* Defining dependencies between parameters.
* Changing the parameter descriptions according to their value.
* Changing tab grouping dynamically.

These dynamic controls are achieved by implementing the *public void handleUIEvent(HashMap<String,Parameter> map,String methodName)* method.

The **“handleUIEvent”** method is called by the framework whenever the user makes a change to one of the parameters.

This method receives the **“HashMap<String,Parameter> map”** of the test method parameters the key is the parameter name as it appears in the parameters panel and the value is a **“Parameter”** object that represents the parameter.

By operating on the parameter instance the programmer can enable and or disable parameters, change its description, tab grouping, type and value.

*Test Parameters Customization Code Example*
The code is an example of the Implementation of the **“handleUIEvent”** method.

~~~~JAVA
package com.aqua.services.multiuser;

import java.io.File;
import java.util.HashMap;

import jsystem.framework.TestProperties;
import jsystem.framework.scenario.Parameter;
import junit.framework.SystemTestCase4;

import org.junit.Test;

public class DynamicUpdateDemonstration extends SystemTestCase4 {
	private File file;
	private File file2;
	private boolean recursive = true;

	/**
	 * Compares the content of files
	 * <code>file1</code>,<code>file2</code>. If file
	 * and file2 are folders compares the content of the files in the folders.
	 * Additional folder comparison parameters: recursive - whether to do a
	 * recursive compare. between the folders
	 */
	@Test
	@TestProperties(name = "Compares the content of folders ${file},${file2}")
	public void testCompareFiles() throws Exception {
	}

	/**
	 * public void handleUIEvent(HashMap<String,Parameter> map,String
	 * methodName) throws Exception {
	 * 
	 * if (file2Object.exists() && file2Object.isDirectory() &&
	 * fileObject.exists() && fileObject.isDirectory()){
	 */
	public void handleUIEvent(HashMap<String, Parameter> map, String methodName) throws Exception {
		Parameter fileParameter = map.get("File");
		Parameter file2Parameter = map.get("File2");
		Parameter recursiveParameter = map.get("Recursive");
		if (fileParameter.getValue() == null) {
			fileParameter.setValue("");
		}
		if (file2Parameter.getValue() == null) {
			file2Parameter.setValue("");
		}
		File fileObject = new File(fileParameter.getValue().toString());
		File file2Object = new File(file2Parameter.getValue().toString());
		/**
		*
		*/
		if (fileObject.isDirectory()) {
			fileParameter.setDescription("Source folder");
		} else {
			fileParameter.setDescription("Source file");
		}

		if (file2Object.isDirectory()) {
			file2Parameter.setDescription("Source folder");
		} else {
			file2Parameter.setDescription("Source file");
		}
		/**
		*
		*/
		if (file2Object.exists() && file2Object.isDirectory() && fileObject.exists() && fileObject.isDirectory()) {
			recursiveParameter.setEditable(true);
		} else {
			recursiveParameter.setEditable(false);
		}
	}

	public File getFile() {
		return file;
	}

	public void setFile(File file) {
		this.file = file;
	}

	public File getFile2() {
		return file2;
	}

	public void setFile2(File file2) {
		this.file2 = file2;
	}

	public boolean isRecursive() {
		return recursive;
	}

	public void setRecursive(boolean recursive) {
		this.recursive = recursive;
	}
}
~~~~

### DynamicUpdateDemonstration Test Class
The **”DynamicUpdateDemonstration”** class contains one test method: the **“testComapreFiles”** this test case gets two parameters, file and file2 as they appear in the previous code example in lines “08” and “09”.
The description of each file parameter that points to a directory is the **“Source folder”**, if it points to a file or to a non existing file, the description will be **“Source file”**. If both file parameters point to directories, the recursive parameter is enabled, otherwise it is disabled.

## Understanding the “handleUIEvent” Method Implementation
The following code examples helps explain the implementation of the **“handleUIEvent”** method, as it appears in the previous code example.

The code demonstrates the map retrieval function of the **“File”** and **“File 2”** Parameter instance representing each test parameter.

~~~~JAVA
Parameter fileParameter = map.get("File");
Parameter file2Parameter = map.get("File2");
Parameter recursiveParameter = map.get("Recursive");
~~~~

If the value of files is “null” the code automatically replaces it with empty string.

~~~~JAVA
if (fileParameter.getValue() == null){
	fileParameter.setValue("");
}
if (file2Parameter.getValue() == null){
	file2Parameter.setValue("");
}
~~~~

If the file parameter points to a directory set description such as **“Source folder”** if the directory is not present or it does not exist it is set it to **“Source file”**

~~~~JAVA
 if (fileObject.isDirectory()){
       fileParameter.setDescription("Source folder");
}else {
       fileParameter.setDescription("Source file");
}
if (file2Object.isDirectory()){
       file2Parameter.setDescription("Source folder");
}else {
       file2Parameter.setDescription("Source file");
}
~~~~

If both the file parameters point to a directory then the code sets the recursive parameter to be editable if not it is disabled.

~~~~JAVA
if (file2Object.exists() && file2Object.isDirectory() && fileObject.exists() && fileObject.isDirectory()){
       recursiveParameter.setEditable(true);
}else {
       recursiveParameter.setEditable(false);
}
~~~~

## System Object Lifecycle
In addition to instancing a system object the framework can also manages the system object lifecycle.

### Initialization and Termination
When a system object is fetched for the first time, it is entered into the internal system map. The next time that the system object is requested there is no need to re-initiate the system object; it is simply fetched from the internal system map. System objects run in one of two life time modes: 

1. Test life time 
2. Permanent life time. 

When running in **“test life time”** mode, the system object is disposed at the end of each test. As a result, the **“close()”** method is called at the end of the test. The next time the system object is requested using the **“getSystemObject”** method; the system object is instantiated again.

When running in **“permanent life time”** mode system object it is disposed of before the test JVM is disposed. The default system object life time mode is **“permanent lifetime”**.

### Pause and Stop
The JRunner allows the user who executes the scenario to pause and stop scenario execution. Before execution of scenario is paused the **“pause”** method of all system objects in framework map is called. When execution is resumed, the **“resume”** method is invoked. 

**Note:** When stopping a tests execution by using the [[images/clip_image0204.gif]] **“stop”** button, the scenario execution is stopped without first disposing the system objects.

## TestListener Class
The system object can implement the interface **“junit.framework.TestListener”** method. By doing so, the system object will be signaled upon test execution of events. An example of a system object that implements the **“TestListener”** interface is as follows: The **“addError”**, **“addFailure"**,**"endTest”** and **“startTest”** are **“TestListener”** methods. The **“startTest”** and **“endTest”** are invoked whenever a test starts and or ends the **“addError”** is called whenever a test fails due to execution error; the **“addFailure”** method is called whenever a test fails due to assertion problem.

*TestListener Class Code Example*

~~~~JAVA
package com.aqua.services.systemobject;
import jsystem.framework.system.SystemObjectImpl;
import jsystem.utils.FileUtils;
import junit.framework.AssertionFailedError;
import junit.framework.Test;
import junit.framework.TestListener;
public class HelloWorldWithTestListener extends SystemObjectImpl implements TestListener{
	private String message;
	private String fileName;
	public void init() throws Exception {
		super.init();
		report.report("Hello world init");
	}
	public void close(){
		report.report("Hello world close");
		super.close();
	}
	public void getHelloMessage() throws Exception {
		report.report("Hello Message",getMessage(),true);
	}
	public void readFromFile() throws Exception {
		String textFromFile = FileUtils.read(getFileName());
		setTestAgainstObject(textFromFile);
	}
	public void writeToFile(String text) throws Exception {
	}
	public String getMessage() {
		return message;
	}
	public void setMessage(String message) {
		this.message = message;
	}
	public String getFileName() {
		return fileName;
	}
	public void setFileName(String fileName) {
		this.fileName = fileName;
	}
	@Override
	public void addError(Test arg0, Throwable arg1) {
		// Will be called
	}
	@Override
	public void addFailure(Test arg0, AssertionFailedError arg1) {
		// TODO Auto-generated method stub
	}
	@Override
	public void endTest(Test arg0) {
		// TODO Auto-generated method stub
	}
	@Override
	public void startTest(Test arg0) {
		// TODO Auto-generated method stub
	}
}
~~~~

## Additional Services
The JSystem Automation Platform contains additional smaller services that are used for a wide range of testing purposes. They include run properties and summary properties.

### RunProperties
Run properties are required in order to enable tests to communicate with each other during a JSystem run. These run properties exist in the context of the test run and are automatically cleared when the test run finishes. In a typical operating setup of the RunProperties service, one test can set a property and another test can read the property and verify its value simultaneously.
*Setting the Run Property Code Example*

~~~~JAVA
* Run properties are properties which
* purpose is to help tests to share information.
* When running in run.mode 1 (1 jvm for all tests) , this is not a problem since
* tests can share data in JVM's memory, but when running in run.mode 2,4
* (jvm for each test and jvm for each internal scenario), tests can't
* share data in JVM's memory, this is when the run properties can be used.
*/
public void testRunProperties() throws Exception {
      RunProperties.getInstance().setRunProperty("myProp", "val1");
}
~~~~

*Reading Property Value Code Example*

~~~~JAVA
/**
* When running this test after {@link #testRunProperties()},
* the value of val will be 'val1'
*/
public void testRunPropertiesSecondTest() throws Exception {
         String val = RunProperties.getInstance().getRunProperty("myProp");
         assertEquals(val,"val1");
}
~~~~

### Summary Properties
Summary properties are run properties that are not deleted between test runs. These summary properties are set by tests and not read by other tests, they are used by two other JSystem services:
* The HTML JReporter
* The JRunner publisher
The summary properties service has four pre defined properties that are created by the framework:
* **Date** – Scenario execution start date and time.
* **Station** – Machine IP.
* **User** – User name taken from local machine.
* **Version** – Version of a tested product. The default setting is set to “unknown”.

*Summary Properties Code Example*

The values of all built-in summary properties can be overridden by the programmer. In order to set the summary properties write the following code:

~~~~JAVA
/**
*/
public void testSummaryProperty() throws Exception {
        Summary.getInstance().setProperty("permanentProperty", "propValue");
}
~~~~

*Summary Properties in the HTML Reporter*

All summary properties are added to the main page of the HTML JReport.

[[images/clip_image0224.jpg]]

