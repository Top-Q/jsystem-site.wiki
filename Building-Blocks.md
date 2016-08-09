# Building Blocks
One of the most important and unique features of the JSystem Automation Platform environment is the fact that it is an automation framework providing service solutions for a varied range of users.

The first type of user is the java developer who builds the system objects and writes java tests. The second type of user is the experienced QA engineer, familiar with the system under test (SUT) but with limited or no knowledge in java programming. This user can take the building blocks that were written by the programmer and build complex scenarios.

The test author has control over the user’s JRunner experience by authoring the scenarios. This is achieved by exposing tests parameters in the JRunner and controlling how they are grouped in tabs, how they are controlled and their order in the list. The test author has the ability to enable and or disable parameters by editing them.

The following section discusses how the tests author implements enhancements and additional capabilities to the scenarios editor.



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

