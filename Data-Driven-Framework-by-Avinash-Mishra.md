## ****Welcome to the Data-Driven Framework by Avinash Mishra wiki!****

This framework is built on the Maven build tool which uses pom.xml to define dependencies of the required JARs. Here are some of the specifications of the given data-driven framework for your Selenium project.

### **Specifications**
<br>**ChromeDriver.exe** : v2.43
<br>**Selenium Client for Java** : v3.13.0
<br>**Apache POI** : v4.0.0
<br>**Log4j** : v1.2.17
<br>**TestNG** : v6.8
<br>**Extent Reports** : v2.41.2

###  **Architechture of the Framework**
This framework consists of src/test/java folder, Resources folder, Container Folder, and Test Report Folder. Apart from these folders, it also contains some files like- ExecutionLog.log, log4j.xml, pom.xml and testng.xml file. Here are the explanation to these files and folders.
<br>
<br><u>**src/test/java**</u>
<br>This folder consists of Java packages, which includes-
* **Base Package:** It consists of Base Test and Base Page Class. Base Test class generalizes the Test level actions whereas Base Page class generalizes all the actions performed by Selenium like click, wait, etc.
* **Controller Package:** This package implements Page Object Model (POM), hence, it contains the class of each page which carries the business logic.
* **Test Package:** This package contains all the TestNG class files wherein test cases are written.
* **Utilities Package:** This package contains all the utility classes like Excel reader utility file, Log file etc.
<br>
<br><u><b>Resources Folder</b></u>
<br> This folder contains all the resources like configuration files, properties file, Excel sheets, etc.
<br>
<br><u><b>Container Folder</b></u>
<br> This folder contains all the external files like chromedriver.exe.
<br>
<br><u><b>Test Report Folder</b></u>
<br> This folder contains all reports generated and screenshot captured by Extent reports.
<br>
<br>
<b><i>Note:</b> Please consult <a href="http://www.theavinashmishra.com/"target="_blank">Avinash Mishra</a> before making any changes to this wiki page. If you want to contribute to this repository then please drop an email.</i>
<br>
<br> Please follow <a href="http://www.inviul.com/" target="_blank">Inviul</a> for more updates on <a href="http://www.inviul.com/selenium-tutorials/" target="_blank">Selenium Tutorials</a>