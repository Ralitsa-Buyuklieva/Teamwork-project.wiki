<div align="center">
<h1>TEST PLAN</h1></br>
<h2>Project Name : PARKING CALCULATOR</h2>
<h3>July 2015</h3>
</div>


###Project Description
<Provide a short description of the purpose of the project. 
This can be copied from section 1.0 of the Project Statement of Work. >

This document is a high-level overview defining our testing strategy for the software calculator required to improve the convenience of (Gerald R. Ford International Airport) travelers to estimate parking costs.
The purpose of the document is to analyze the business requirements to test and to examine the software,
and to define the implemented quality regarding the requirements.

### Testing Scope
<Define a scope for the testing described in this test plan.  
The scope should indicate what is being tested, is testing for a complete system or segment of a system. >

The Parking Calculator is completed and already available for public use on the website of the Gerald R. Ford International Airport.

### Testing Assumptions/ Constraints
<This section identifies internal or external items or activities that could adversely impact the testing effort. >

<strong>1 :</strong> The feature will be available only via the WEB site of Gerald R.Ford International Airport (<a href="http://www.grr.org/parking-calculator.php">http://www.grr.org/parking-calculator.php</a>).<br></br>
<strong>2 :</strong> The calculations from the parking calculator may vary from the original price for the parking service, depending from the exact time of departure and arrival. This will be clearly stated with introduction of the feature.

### Risks
<Identify risks items or activities associated to testing that could impact the testing schedule, budget, content or quality.  
A risk is a potential danger, peril or hazard that could prevent testing activities from being completed effectively. >
There are currently no risks for the Testing Process.

### Testing Objectives
<Identify any testing objectives defined for testing.  
The objectives can encompass the testing vision, critical considerations or standards for use in testing.  
Identify each test objective using a Test Objective ID and tie the ID to a Test ID and Requirements ID. >

The objective our test plan is to find and report as many bugs as possible to improve the integrity of our program.
As the software is for calculating parking rates the main functionality of the software - the calculation - is the main testing objective. The Calculator is already live for end users and the Black-box test Technique is to be performed focused on <a href="https://en.wikipedia.org/wiki/Equivalence_partitioning">Equivalence Partitioning</a> and <a href="https://en.wikipedia.org/wiki/Boundary-value_analysis">Boundary Value Analysis</a>.

######_Equivalence Partitioning_
In considering the inputs for our equivalence testing, the following types will be used:
* VALID input values – Test values within boundaries of the specification equivalence classes. This shall be input data the program expects and is programmed to transform into usable results.
* INVALID input values – Test equivalence classes outside the boundaries of the specification. This shall be input data the program may be presented, but that shall not produce any meaningful output.
The equivalence partitioning technique is a test case selection technique in which the test designer examines the input space defined for the system under test and seeks to find sets of input that are, or should be, processed identically.

######_Boundary Value Testing_
The acceptable range of values for this application are unknown for our team. Due to the limitations of the GUI, the developers also limited the size of the input values to three digit integers. The valid and invalid ranges are defined along with the corresponding valid and invalid boundary test values.

### Resource Requirements
<This section identifies the staffing and hardware / software resources 
required by this plan for the testing effort to be successful. >
The testing will be performed from the user's standpoint and for that purposes, any kind of PC, Laptop, Tablet, Mobile phone or any device with Internet connection and Web Browser is compatible for the testing process

### Staff Requirements
<Provide sufficient information to identify the staffing and skills 
required to perform the indicated testing and assign each staff member to a team, if appropriate.  
Provide staffing for each type of test activity requiring support. >
<The Resource table identifies the staffing, skills and responsibilities required to support this test plan. >
The following Resource table identifies the staffing, skills and responsibilities required to support this test plan.
<div align="center"> 
<table style="width:100%">
  <tr>
    <td>Resource</td>
    <td>Skills Required</td>
    <td>Training Needs</td>
    <td>Responsibilities</td>
  </tr>
  <tr>
    <td>Krasimir Boev</td>
    <td>JAVA, Selenium WebDriver, <br></br>IntelliJ IDEA, MAVEN Project </td>
    <td> - </td>
    <td>Test Preparation, Execution,<br></br>Reporting and Automation.</td>
  </tr>
  <tr>
    <td>Ralitsa Buyuklieva</td>
    <td>Usage of Bug tracking systems and Issue tracking systems; Excellent knowledge about web applications and web services; Familiar with HTML technologies</td>
    <td>Automation experience (Selenium, Java);</td>
    <td>Writing SRS documents, Defining test plans, Creating and Executing manual and automated test cases; Analyzing test results</td>
  </tr>
  <tr>
    <td>Petyr Ignatov</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Petya Slavcheva</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>
</div>

### Hardware Requirements
<List the hardware (specially configured PC, servers, etc) required to perform testing defined in the test plan.  
Identify the type of hardware required, hardware configuration needed and whether the hardware is installed 
or needs to be ordered. >

The software under test is already hosted and available. No additional Hardware required.
For the test automation process is required a standard PC with minimum 4GB of RAM and 2,5 GHz of CPU.

### Software Requirements
<List non-standard software products (for example, Windows XP) needed to satisfy testing configurations 
for testing defined in the test plan.  The software is used to support the deliverable being tested.  
Identify the software by title, version and indicate if the software is installed or needs to be ordered. >

For the test automation development process is required :
1. <a href="http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html">JAVA SE Development Kit 8</a> - Java SE (formerly J2SE) is the basic Java environment. In Java SE, you make all the "standards" programs with Java.
2. <a href="https://download.jetbrains.com/idea/ideaIC-14.1.4.exe">IntelliJ IDEA Community Edition 14.1.4</a> -  a Java integrated development environment (IDE) for developing computer software.

### Test to Execute
<Identify the phases and types of testing covered by the test plan.  
Include a description of each test phase or type.  The testing can include any or all of the following:  
Unit, SIT, User Acceptance, and Production Verification, performance, 
usability, migration, conversion, online, communications, regression or stress. >

<div align="center"> 
<table style="width:100%">
  <tr>
    <td>ID</td>
    <td>DESCRIPTION</td>
  </tr>
  <tr>
    <td>PC_1</td>
    <td>[FR1_5] Verify that the system always introduce the following message : <i>‘Please do not use military time increments in the calculator. Doing so will result in inaccurate estimates.’</i></td>
  </tr>
   <tr>
    <td>PC_2</td>
    <td>[BR_4] Verify that the parking cost is calculated only for current or future date.</td>
  </tr>  <tr>
    <td>?</td>
    <td></td>
  </tr>  <tr>
    <td>?</td>
    <td></td>
  </tr>  <tr>
    <td>?</td>
    <td></td>
  </tr>  <tr>
    <td>?</td>
    <td></td>
  </tr>  <tr>
    <td>?</td>
    <td></td>
  </tr>  <tr>
    <td>?</td>
    <td></td>
  </tr>  <tr>
    <td>?</td>
    <td></td>
  </tr>  <tr>
    <td>?</td>
    <td></td>
  </tr>  <tr>
    <td>?</td>
    <td></td>
  </tr>
</table>
</div>

### Testing Schedule
<Identify the projected start and stop dates for each planned test.  
List the test in chronological order and include the exit (success criteria) required for each test.  
For example: >
<div align="center">
<table style="width:100%">
  <tr>
    <td>Phase</td>
    <td>Projected Start Date</td>
    <td>Projected End Date</td>
    <td>Exit (Success) Criteria</td>
  </tr>
  <tr>
    <td>Planning</td>
    <td>23 Jul 2015</td>
    <td>10 Aug 2015</td>
    <td>High level planning should be completed.<br></br>Some of the deliverables are: Test Plan and SRS.</td>
  </tr>
  <tr>
    <td>Design</td>
    <td>10 Aug 2015</td>
    <td>14 Aug 2015</td>
    <td>Ccompleted are all the required Test Cases<br></br>and Requirements Coverage.</td>
  </tr>
  <tr>
    <td>Test Execution<br></br>and Reporting</td>
    <td>14 Aug 2015</td>
    <td>21 Aug 2015</td>
    <td>All test Cases Executed and Reported.</td>
  </tr>
<tr>
    <td>Testing Closure</td>
    <td>21 Aug 2015</td>
    <td>22 Aug 2015</td>
    <td>Summarize.</td>
  </tr>
</table>
</div>

### Test Deliverables
<Provide a list of planned deliverables expected from the testing activities.  
Identify the deliverable, file name and location used to store the deliverable.  
The deliverables can consist of test results, test plans, reports, test log or the results of other testing activities. >

* Software Requirements Specification.
* Test plan document - this document should address testing objectives, criteria, standards, schedule and assignments, and testing tools.
* Test Automation source code.

### Testing Tools Used
<Identify automated or other tools used for testing.  
Explain the tools capabilities, the person having implementation responsibility 
and the knowledge needed to install / use the tools. >

1. <a href="https://download.mozilla.org/?product=firefox-stub">FireFox v34.0 (or above)</a> - highly popular free web browser that more than 500 million people worldwide are using to surf and interact with the Internet. Firefox is available for Linux, Mac, Windows, handheld devices, and in more than 70 different languages.
2. <a href="http://release.seleniumhq.org/selenium-ide/2.9.0/selenium-ide-2.9.0.xpi">Selenium IDE v2.90</a> -  is a fully-featured Integrated Development Environment (IDE) that installs as a plugin in Mozilla Firefox and enables developers to test their web applications through Selenium. With the Selenium IDE, you can record user interactions with the web browser and play them back to test for errors.
3. <a href="https://addons.mozilla.org/firefox/addon/firebug/">Firebug v2.0.7</a> - Firebug integrates with Firefox to put a wealth of web development tools at your fingertips while you browse. You can edit, debug, and monitor CSS, HTML, and JavaScript live in any web page.
4. <a href="https://github.com/"> GitHub</a> - a Web-based Git repository hosting service, which offers all of the distributed revision control and source code management (SCM) functionality of Git as well as adding its own features.  
5. For bug tracking we will use GitHub Issues - a great way to keep track of tasks, enhancements, and bugs for your projects. They're kind of like email—except they can be shared and discussed with the rest of your team. Most software projects have a bug tracker of some kind. GitHub's tracker is called Issues, and has its own section in every repository.

### Testing Approaches
<Define the procedures used in the testing process.  
The definition can include any of the following processes: Validation, Retesting, Approval, 
and Status reporting (include timing, type or level of detail, and persons reporting and receiving reports).  
Identify the criteria, and participants for making a final ("Go / No Go") decision.  
Define the Setup and Configuration Management procedures needed to ensure appropriate components are tested, 
appropriate data is used, and results are appropriately captured and stored. >

### Project Libraries
<Identify the project libraries (programs, tools, data etc) used in the testing process; 
include the location and path for accessing the libraries. >

No additional Libraries will be used for the Testing Purposes.

### Test Data Requirements
<Identify at a high level the sources, types of test data needed and how the test data will be gathered.  
Indicate if the test data is manually generated, shared with other test groups or a production data extract.  
Describe any dependencies (results of a production run, etc.) on gathering test data.  
Indicate if the test data should be backed up prior to use, restored after use or saved after processing completes.  
If separate test data is needed for specific phases and types of planned tests, 
associate the appropriate test data to each planned test.
Note:  Sub-heading can be used to further describe test data requirements 
when the requirements for test data creation are complex or lengthy. >

All the requirement data will be specified in each respective Test.

### Test Case Development Strategy
<Define the strategy used to develop test cases for the planned testing.  
Identify how each test case is tied to a functional requirement.  
To ensure all functional requirements are tested, build a table containing the headings “Functional Requirements ID”, 
“Test Case ID”, “Test Case Description” and “Test Case Priority”. >
Test Cases and Test Results information will be available in the <a href="https://github.com/Ralitsa-Buyuklieva/Teamwork-project/blob/master/Test-Cases_Parking_Calculator.xlsx">Test-Cases_Parking_Calculator</a>

### Testing Environment
<Identify the testing environment required for each test phase or type defined by the test plan.  
Information can be presented in the form of a table containing test type and the environment 
where the testing will be performed.  
Provide information about specific requirements needed in the environment to execute the tests. >

Parking Calculator is Web application that is live and the only requirement regarding the testing activities is Internet connection.