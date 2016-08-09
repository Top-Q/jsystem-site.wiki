# Parameter Reference

The test parameters panel has been extended to allow setting of parameters values during runtime by reference to other JSystem components.

Parameters values can refer to:

- RunProperties properties.
- Summary properties.
- Sut file.
- Random value by range (for numerical values).
- Random value from group.

The parameter types that can be referenced are: Strings, File, Date, Integer, Long, Float, Double. Value parameter types such as: enum, or boolean cannot have reference in them.

The general syntax for reference is: **${\<Type\>:\<reference\>}**

## Working with Parameter Values - Reference Example

In order to work with parameters values references, perform the following:

1. Write a test with parameter.
2. In JRunner select the test and add it to the scenario.
3. Open the parameters panel of the test.
4. Add a reference.

[[images/JSystemAutomationFrameworkFunctionality/img19.jpeg]]

5. Zoom in:

 [[images/JSystemAutomationFrameworkFunctionality/img20.png]]

6. In this example we added a reference to the SUT file

At run time, before test is executed, the system will go to the SUT file, to the Xpath "**device1/ip**" and will replace "**${sut:device1/ip}"** with the value found in the SUT file.
