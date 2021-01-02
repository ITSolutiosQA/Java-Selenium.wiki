
•	What is Class in Java?
Class is a blueprint or a set of instructions to build a specific type of object. Class in Java determines how an object will behave and what the object will contain. Classes help you take all the properties and behaviors of an object in your program, and combine them into a single template.
In general, class declarations can include these components, in order:
o	Modifiers: A class can be public or has default access.
o	Class Keyword: Class keyword is used to create a class.
o	Class Name: The name should begin with a initial letter (capitalized by convention).
o	Superclass(if any): The name of the class’s parent (superclass), if any, preceded by the keyword extends. A class can only extend (subclass) one parent.
o	Interfaces (if any): A comma-separated list of interfaces implemented by the class, if any, preceded by the keyword implements. A class can implement more than one interface.
o	Body: The class body surrounded by flower braces, { }.

•	What is Interface in Java?
An interface in Java is a blueprint of a class. It has static constants and abstract methods. 
The interface in Java is a mechanism to achieve abstraction. There can be only abstract methods in the Java interface, not method body. It is used to achieve abstraction and multiple inheritance in Java.
In other words, you can say that interfaces can have abstract methods and variables. It cannot have a method body.
In Java, interfaces are declared using the interface keyword. All methods in the interface are implicitly public and abstract.
Note: To implement multiple interfaces, separate them with a comma

Why do we use interface?
o	It is used to achieve total abstraction.
o	Since java does not support multiple inheritance in case of class, but by using interface it can achieve multiple inheritance.
o	It can be used to achieve loose coupling.

•	What is a method in Java?
A method is a block of code or collection of statements or a set of code grouped together to perform a certain task or operation. Methods allow us to reuse the code without retyping the code. In Java, every method must be part of some class. It also provides the easy modification and readability of code, just by adding or removing a chunk of data known as parameters. The method is executed only when we call or invoke it.
In Java, there are two types of methods:
o	User-defined Methods: We can create our own method based on our requirements.
o	Standard Library Methods: These are built-in methods in Java that are available to use.

	Why use methods? 
o	To reuse code: Define the code once and use it many times.

•	What is Maven?
Maven is a powerful project management tool that is based on POM (project object model). It is used for projects build, dependency and documentation. It simplifies the build process. 
In short terms we can tell maven is a tool that can be used for building and managing any Java-based project. Maven make the day-to-day work of Java developers easier and generally help with the comprehension of any Java-based project.
	Maven pom.xml file
POM means Project Object Model is key to operate Maven. Maven reads pom.xml file to accomplish its configuration and operations. It is an XML file that contains information related to the project and configuration information such as dependencies, source directory, plugin, goals etc. used by Maven to build the project
	Pros and Cons of using Maven
Pros: Maven does a lot of helpful task like
o	We can easily build a project using maven.
o	Maven can add all the dependencies required for the project automatically by reading POM file.
o	Maven provides project information (log document, dependency list, unit test reports etc)
o	Maven is very helpful for a project while updating central repository of JARs & other dependencies.
o	One can easily build their project to jar, war etc. as per their requirements using Maven without doing any scripting.
o	Using maven we can easily integrate our project with source control system (such as Git)
o	Adding a new dependency is very easy. One has to just write the dependency code in POM file.
Cons:
o	It needs the maven installation in the system for working & maven plug-in for the IDE.
o	If the maven code for an existing dependency is not available, then one cannot add that dependency using maven.

	Maven Repository
Maven repositories are directories of packaged JAR files with some metadata. The metadata are POM files related to the projects each packaged JAR file belongs to, including what external dependencies each packaged JAR has. 
	Maven has three types of repository:
Maven searches for dependencies in these repositories. First maven searches in Local repository then Central repository then Remote repository if Remote repository specified in the POM.
1.	Local repository- A local repository is a directory on the machine of developer. This repository contains all the dependencies Maven downloads. Maven only needs to download the dependencies once, even if multiple projects depend on them (e.g. ODBC).
2.	Central repository- The central Maven repository is created Maven community. Maven looks in this central repository for any dependencies needed but not found in your local repository. Maven then downloads these dependencies into your local repository. 
3.	Remote repository- Remote repository is a repository on a web server from which Maven can download dependencies. It often used for hosting projects internal to organization. Maven then downloads these dependencies into your local repository.

•	What is  TestNG

TestNG (Test Next Generation) is the testing framework. TestNG is inspired from JUnit and NUnit, but it has a new functionality that makes this framework more powerful and easier. TestNG is designed in such a way that it covers all the categories of tests comprising unit, functional and integration.

TestNG eliminates most of the limitations of the older framework and gives the developer the ability to write more flexible and powerful tests with help of easy annotations, grouping, sequencing & parametrizing.
Using TestNG, you can generate a proper report, and you can easily come to know how many test cases are passed, failed, and skipped. You can execute the failed test cases separately.
	What are the Benefits of TestNG?
There are a number of benefits but from Selenium perspective, major advantages of TestNG are:
o	It gives the ability to produce HTML Reports of execution
o	Annotations made testers life easy
o	Test cases can be Grouped & Prioritized more easily
o	Parallel testing is possible
o	Generates Logs
o	Data Parameterization is possible
	TestNG Features
o	Supports annotations.
o	TestNG uses more Java and OO features.
o	Supports testing integrated classes (e.g., by default, no need to create a new test class instance for every test method).
o	Separates compile-time test code from run-time configuration/data info.
o	Flexible runtime configuration.
o	Introduces ‘test groups’. Once you have compiled your tests, you can just ask TestNG to run all the "front-end" tests, or "fast", "slow", "database" tests, etc.
o	Supports Dependent test methods, parallel testing, load testing, and partial failure.
o	Flexible plug-in API.
o	Support for multi threaded testing.

