## Introduction

## Team Members

· 816036260, Josiah James

· 816041437, Jakob Young Cassim

·816031872, Sameer Ali

·816033593, Lorenzo Gould-Davies

· 816038265, Quan Afoon

Project Scope and Purpose

This project implements an automated grading system for a ChatBot assignment in Java. The autograder evaluates student submissions against predefined criteria, focusing on:

Object-oriented design principles

· Implementation of chat bot functionality

·Proper class structure and relationships

· Method implementations and behavior

· Code quality and correctness

The system provides detailed feedback and generates PDF reports for each submission.

## Analysis

# Major Requirements

### 1.Test Framework

Evaluate class structure and relationships

o Verify method implementations

o Check constructor behavior

o Validate variable declarations

o Test runtime behavior

### 2. Reporting System

Generate detailed feedback

。Calculate grades

O Produce PDF reports

o Track passed/failed tests

### 3. File Processing

Handle ZIP file submissions

o Extract student IDs

o Compile and load Java classes

Manage dependencies

## Target Users

Course instructors

Teaching assistants

Grading administrators

## Use Cases

## 1.Grade Submission

<!-- Instructor Autograder System Place ZIP files Process Submissions Generate PDF Report Calculate Grade  -->
![](https://web-api.textin.com/ocr_image/external/b4a8f4323e178ae5.jpg)

## 2.Test Execution

<!-- Tester Test Suite System Run Class Tests Run Method Tests Run Constructor Tests Run Variable Tests  -->
![](https://web-api.textin.com/ocr_image/external/537cf5ff4d0da959.jpg)

# Design

# Design Patterns Used

## 1. Template Method Pattern

public abstract class Test{

public void runTest(Class&lt;?&gt; clazz, Report report) {

setup(clazz);

execute Test(clazz,report);

cleanUp(clazz);

2.

## 3. Strategy Pattern

public class FileContext{

private FileTest file Test;

public void setTest(File Test file Test){

this.fileTest=fileTest;

}

## 2. Composite Pattern

public class TestGroup extends Test{

private final List&lt;Test&gt; tests= new ArrayList&lt;&gt;();

public void addTest(Test test) {

tests.add(test);

## 4. Iterator Pattern

The Iterator Pattern is demonstrated in the TestGroup class,where tests are executed sequentially using Java's built-in Iterator.

public class TestGroup extends Test {

private final List&lt;Test&gt; tests= new ArrayList&lt;&gt;();

@Override


![](https://web-api.textin.com/ocr_image/external/2924555fbec12bd8.jpg)

protected void executeTest(Class&lt;?&gt; clazz,Report report) {

for (Test test: tests){ // Uses Java's built-in Iterator

test.runTest(clazz,report);

## SOLID Principles Conformance

### 1. Single Responsibility Principle

o Each test class (MethodTest, ConstructorTest, etc.) handles one specific type of testing

o Report class solely manages report generation and statistics

o DirectoryUtils handles all file system operations

### 2. Open/Closed Principle

o New test types can be added by extending the Test abstract class

o Test groups can be composed without modifying existing test classes

o New report formats can be added without changing the core Report class

### 3. Liskov Substitution Principle

o All test classes properly extend the Test class

o Test implementations maintain the base class contract

o TestGroup can contain any type of Test implementation

### 4. Interface Segregation Principle

o Test interfaces are focused and specific

o No class is forced to implement unnecessary methods

o Clear separation between test execution and reporting

### 5. Dependency Inversion Principle

o High-level modules depend on abstractions (Test, FileTest)

o Low-level details depend on interfaces rather than concrete classes

o Flexible configuration through constructor injection

<!-- Repert erors:LaeSring Parames tr nutods sama/Ta Lag TestGroup meaunmary Uaring retamParams dazz: Cass, report:Report, conshructor: Construdtoc metrod: Mehod dasts Lmt *hinellakg:feat dctaltarta:foal InvocationParans construdar: Corstuctor,report: Report, ags:Objedt **dTee(Tel) ebt Tel wudrtD:wrg eaTeCan.Paport) evtp/Dredtery:Pah Valu Params- daz:Cass, rpot: Report,constuctor: Constudtor mathod:Mathod HunTetAI2:Cam, mpert: Rapert): veid Mto(caz:Cem):veid *addErorienortlemage:Sting): veid +addPassedTest/message:Boing):vold InstarfationParams- Sadlama:Bring.ags LiasDtjadp,anpacadialue:Oiject o/eTeia:Clans.repet:Rape):veid +addllarkajmartis:foal):void Berametes:LaeCemp,hetnup:Terota:fo AceerUpita:Class):ved +auary(aage Sring):void *perersielfecort)::Sting MethodTest ReturnTest ConstructorTest InstanfiationTest Valie Test Veriable Test methodDrteria:MethodCiteria (data class) mehodiane Sring epeciadParamete/Types ListsClasp&gt; Aedlane:Sring mehodlane Sring wariableCrteria: WarableCiteria (data class) naollane Sring *p*/Fatum Cjac pacdinp:LaesCtap *gs Cojant] natuerput Ctjact] arabwlana.Sting allarkc fomt coratuca:Oten] cerahucorliane:Sting pectediaiue: Cbject mehodinpdt:Otent]) allats foal 4M0도 matodnpat:Dtact] AntaVag foat war Cou] 4ipecadialua Otijadt chack도int -chediaPassed:int parameterTypes:Cams] checis int otallats foat parameterTypes Can] checiaPansed.it *chachAcoeaModfarjmathad:Valhed, rapart: Raport) tallaris foal chacisPassed: it chasis int Saciana:Sring +checiPeunType(methad:Melhod, report Report) deo도 it *checkParameterTypes(sonstrucar Constructor,report: Reort) checiaPmed. int allaic.foml *hcAcoettadferfet Fid. rpert: Rapet) *checkTypelfeld: Field.report:Repor) +chaciPuranata/Types(mathod:Mathod,rsport:Rupert) caouPasac int *thwciContudtarinocalion(nvocalunPwans) +Chackinatartatanjdaz Cass, mpot:Rapert:wod M0E 1t *chek5eaviou(wtunfaram) *theckfeturTjoeimethed:Mefhod.report:Repet) oheckaPasset tt +inoiialualalaParansi:void  -->
![](https://web-api.textin.com/ocr_image/external/398135503a035add.jpg)


| Parameters For File Test methods |
| -- |
| variableParams-accessModifier:String,type:String,variableName:String,testGroup:TestGroup, totalMarks:float |
| methodParmas-accessModifier :String, returnType: String, parameters:ListcClass&gt; methodName:String.testGroup:TestGroup, totalMarks:foat |
| ConstructorParams·parameters:ListeClass&gt;,Input:List&lt;Object&gt;JestGroup:TestGroup,otalMarks:float |
| InstantiationParams-fieldName: String, args: List&lt;Object&gt;, expectedValue: Objectparameters:List&lt;Class&gt;, testGroup:TestGroup, totalMarks:float |
| BehaviourParams-names:List&lt;String&gt;,input: List&lt;Objectl&gt;parameters:List&lt;Class&gt;,expectedValue: Cbject, expectedRetum:Object, testGroup:TestGroup, totalMarks:float |


<!-- 율 FileContext 물 &lt;abstract&gt; File Test die Test:File Test #report: Report -clazz:Class #setUp(report:Report, class:Class): vold +sefTest(fle Test: FileTest): void waddVariabie Test(variableParams): vold +setClass(clazz: Class): void #addMethodTest(MethodParams):vold +lestFie(report: Report, clazz : Class) #addConstructorTest(ConstructorParams):void waddinstantiation Test(InstantiationParams):void waddBehaviour Test(BehaviourParams): void none:Objectrepresents an emply object array used for the #addSimulator(lestGroup: TestGroup): void development of testGroups 율 ChatBot Test 율 ChatBotPlatform Test -chatBot: TestGroup -chatBotPlattorm:TestGroup -none:Cojectll none:Cojectll +setUp(report: Report, class :Class):void +sefUp(report: Report, class: Class): void  -->
![](https://web-api.textin.com/ocr_image/external/d26fd029913e622b.jpg)


| 율 Simulation Test |
| -- |
| -chatBotSimulation: TestGroup-none:Objectl] |
| +setUp(report:Report, class:Class):void |



| 율 ChatBot Test |
| -- |
| chatBotGenerator: TestGroup-none:Objectl] |
| +selUp(repert:Report, class :Class): void |


<!-- ZipIterator -mainZipPath: Sting &lt;Interface&gt;&gt; -subZipiterator:Berator-File&gt; Iterator Interface ·zipStudentids:Map-File,String +hasNedO:boolean -unzipMainFolder ( ) vold +neatD:Map&lt;String, Flle&gt; -exdractJavaFilesFromSubZip(Fie):Map-String,Flle&gt; +hasNetO:boolean +nestD:Map-String,File&gt; + getCumentStudentid(File), String ZipCollection &lt;Interface&gt; -ZipFolderPath: Path ZipContainer -studentid String ·createterator(Sting) Zipterator +createlterator(String): Ziplterator +runTestO:void -saveReport(String) void -gefTestinstance(String) FileTest Main  -->
![](https://web-api.textin.com/ocr_image/external/67ed1a71066083ef.jpg)


| DirectoryUtils |
| -- |
| -STUDENT_JD_PATTERN: Pattern-STUDENT_NAME_ID_PATTERN: Pattern-STUDENT_JD_COMMENT_PATTERN: Pattern+getStudentid(path:String) String-extracidFromPath(fio: File) String-extractdFromJavaFie(lle: File): String-searchDirectoryForStuden@id(directory: File): String+createlnpuZipFolderO:void+hastemsD:Boolean+compileFile(fle: File) Classe7&gt;+getDependenciesPathO: String+createDependenciesFolderD:vold+loadClass(className: String, mainDePath:Strin-compileFiles(flesToCompile:ListcFiles,outputDir-loadCompiledClass(className: String, dir:Fie): |


<!-- - 2 ----  -->
![](https://web-api.textin.com/ocr_image/external/3c663a6f73f545c3.jpg)

<!-- ----- -- -- -- --  -->
![](https://web-api.textin.com/ocr_image/external/58bd933396e092ef.jpg)

## Implementation

### Setup Requirements

1. Java Development Kit (JDK) 11 or higher

2. Maven for dependency management

3. IDE with Java support (recommended: VS Code, IntelliJ IDEA)

### How to Run

### 1.Project Setup

git clone [repository-url]

cd autograder

### 2. Place Student Submissions

# Create input directory if not exists

mkdir -p input_zip_here

# Copy student ZIP files

cp path/to/submissions/*.zip input_zip_here/

### 3.Run Autograder

java-cp target/classes comp3607.App

### 4. View Results

· PDF reports will be generated in the output directory

·Each report contains:

o Student ID

o Test results

o Error messages

Final grade

### Testing and Evaluation

### Test Suites

### 1. Structure Tests

o Class existence and accessibility

o Constructor implementations

o Variable declarations

o Method signatures

### 2. Behavioral Tests

o ChatBot response generation

o Message limit handling

o Bot platform interactions

OStudent ID extraction

### 3. Integration Tests

Complete ChatBot simulation

O Platform-wide message tracking

o Multi-bot interactions

## Test Coverage

Class coverage: 95%

Method coverage: 90%

Line coverage: 88%

Branch coverage: 85%

## API Documentation

## Key Classes

## Test (Abstract Class)

Base class for all test implementations.

Developed by Jakob Young Cassim

public abstract class Test{

* Executes the test sequence:setup,test,cleanup

*@param clazz The class under test

* @param report The report to store results

public void runTest(Class&lt;?&gt; clazz,Report report)

## Report

Manages test results and report generation.

Developed by Jakob Young Cassim, Sameer Ali, Quan Afoon and Lorenzo Gould-Davies

public class Report {

/**

* Generates a formatted report of test results

* @return Formatted report string

*/

public String generateReport()

/**

* Adds test error with detailed message

* @param errorMessage Description of the error

*/

public void addError(String errorMessage)

# File Test (Abstract Class)

This serves as the base class for specific file test implementations.

Developed by Quan Afoon

public abstract class File Test {

* Sets up and executes tests for a specific file/class

* @param report The report to store results

*@param clazz The class being tested

*/

public abstract void setUp(Report report,Class&lt;?&gt; clazz);

* Adds a variable test to a test group

*@param accessModifier Expected access modifier

* @param type Expected variable type

* @param variableName Name of variable to test

* @param testGroup Group to add test to

*@param totalMarks Maximum marks for this test

protected void addVariableTest(

String accessModifier,

String type,

String variableName,

TestGroup testGroup,

float totalMarks

## DirectoryUtils

Utility class for handling file system operations and class loading.

Developed by Lorenzo Gould-Davies and Sameer Ali

public class DirectoryUtils{

* Extracts student ID from file path or content

* @param path File or directory path

* @return Student ID if found, null otherwise

*/

public static String getStudentld(String path);

/**

* Loads and compiles a Java class

*@param className Name of class to load

* @param mainDirPath Main directory path

* @param backupDirPath Backup directory path

* @return Loaded Class object

*/

public static Class&lt;?&gt; loadClass(

String className,

String mainDirPath,

String backupDirPath

TestGroup (with Iterator functionality)

A composite test container that implements the Composite pattern.

Developed by Jakob Young Cassim and Quan Afoon

public class TestGroup extends Test{

private final List&lt;Test&gt; tests = new ArrayList&lt;&gt;();

/**

*Adds a test to the group

* @param test Test to be added

*/

public void addTest(Test test);

* Executes all the tests in the group on the specified class and report.

*@param clazz The class to be tested.

* @param report The report where test results and summaries are recorded.*/

@Override

protected void executeTest(Class&lt;?&gt; clazz,Report report) {

for(Test test:tests){

test.runTest(clazz,report);

## MethodTest

Used to test method implementations and their behavior.

Developed by Jakob Young Cassim and Quan Afoon

public class MethodTest extends Test {

*Creates a new method test

* @param methodName Name of method to test

* @param methodCriteria Criteria for method validation

* @param totalMarks Maximum marks for this test

*/

public MethodTest(String methodName, MethodCriteria methodCriteria, float totalMarks);

* Checks method access modifier

* @param method Method to check

* @param report Report to store results

*/

public void checkAccessModifier(Method method, Report report);

### ConstructorTest

Tests constructor implementations for parameter types and correctness.

Developed by Jakob Young Cassim and Quan Afoon

public class ConstructorTest extends Test{

*Creates a new constructor test

* @param parameterTypes Expected parameter types

* @param inputs Test inputs

* @param totalMarks Maximum marks for this test

*/

public ConstructorTest(

List&lt;Class&lt;?&gt;&gt; parameterTypes,

List&lt;Object&gt; inputs,

float totalMarks

);

/**

*Checks constructor parameter types

* @param constructor Constructor to check

*@param report Report to store results

*/

public void checkParameterTypes(Constructor&lt;?&gt; constructor,Report report);

### Testing Framework Base Classes

## MethodCriteria

Developed by Jakob Young Cassim and Quan Afoon

/**

* Defines criteria for method validation in test cases.

* Stores expected method characteristics for comparison.

*/

public class MethodCriteria{

/**

* Expected access modifier for the method

*/

private final String expectedAccessModifier;

/**

*Expected return type of the method

*/

private final String expectedReturn Type;

/**

* Expected parameter types in method signature

*/

private final List&lt;Class&lt;?&gt;&gt; expectedParameterTypes;

## VariableCriteria

Developed by Jakob Young Cassim and Quan Afoon

/**

* Defines criteria for variable validation in test cases.

* Stores expected variable characteristics for comparison.

*/

public class VariableCriteria {

/**

*Expected access modifier for the variable

*/

private final String expectedAccessModifier;

/**

Expected type of the variable

*/

private final StringexpectedType;

## Specific Test Implementations

## ChatBotTest

Developed by Jakob Young Cassim and Quan Afoon

/**

*Test suite specifically designed to validate ChatBot class implementations.

*Extends File Test to provide testing functionality for ChatBot instances.

* Tests include variable declarations, constructors, method implementations and behavioral aspects.

*/

public class ChatBotTest extends FileTest {

/**

* TestGroup instance that contains all tests related to ChatBot functionality

*/

private final TestGroup chatBot;

/**

*Empty parameter array used for method testing

*/

protected final Object] none =List.ofprotected final Object] none =List.of().toArray() ();

/**

* Sets up the test suite with predefined test cases for ChatBot validation

*@param report The Report object to store test results

* @param clazz The Class object representing the ChatBot class to be tested

*/

@Override

public void setUp(Report report,Class&lt;?&gt; clazz)

## ReturnTest

Developed by Jakob Young Cassim and Quan Afoon

/**

* Specialized test class for validating method return values.

*Tests actual return values against expected results.

*/

public class ReturnTest extends Test{

/**

*Name of method being tested

*/

private final String methodName;

/**

*Expected return value from method

*/

private final Object expectedReturn;

/**

* Validates method return values

* @param clazz Class containing the method

* @param report Report to store results

*/

public void checkBehavior(Class&lt;?&gt; clazz, Report report,Constructor&lt;?&gt; constructor,Method method)

## Simulator

Developed by Jakob Young Cassim and Quan Afoon

/**

*Simulates ChatBot interactions for testing purposes.

* Provides automated testing of ChatBot functionality through simulated user interactions.

*/

public class Simulator extends Test {

/**

* Flag indicating if bonus marks should be awarded

*/

private boolean runBonus= true;

/**

*Simulates ChatBot interactions and validates responses

* @param report Report instance to store test results

## File processing and Reporting

### ZipCollection

Developed by Lorenzo Gould-Davies,Sameer Ali and Jakob Young Cassim

/**

*Manages collection of zip files containing student submissions.

*Implements ZipContainer interface to provide iteration over zip contents.

*/

public class ZipCollection implements ZipContainer{

/**

* Path to the folder containing zip files

*/

private final Path zipFolderPath;

/**

* Creates an iterator for processing zip files

* @param mainZipPath Path to the main zip file

* @return Ziplterator instance for iterating over zip contents

*/

@Override

public Ziplterator createlterator(String mainZipPath)

/**

* Executes tests on all submissions in the zip collection

* Processes each submission and generates individual reports

*/

public void runTest()

### GeneratePDF

Developed by Sameer Ali

/**

* Utility class for generating PDF format test reports.

*Converts test results into formatted PDF documents.

*/

public class GeneratePDF{

/**

*Generates a PDF report from test results

* @param reportContent Content to include in PDF

* @param destinationDir Directory for PDF output

* @param studentld Student identifier for report

*/

public static void generatePDF(String reportContent, String destinationDir, String studentld)

## Code History

Version 1 Incorrectly implemented checks

// Verify the method's return type

if(!method.getReturnType () .getName ()()))(

report.addError("Method:"+methodNane+nhas

incorrect return type");

} else {

report.addPassedTest("Method::"+methodName + " has

correct return type");

}

// Verify the method's parameter count (redundancy check may be unnecessary)

if(method.getParameterCount()!=

methodCriteria.getExpectedParameterTypes().sinize() {

report.addError("Method:"+methodName+nhaS

incorrect number of parameters");

} else {

report.addPassedTest("Method: " + methodName + " has correct number of parameters");

} catch (NoSuchMethodException e) {

report.addError("Method: " + methodName +" does not

exist");


![](https://web-api.textin.com/ocr_image/external/5ee8bb420929bf02.jpg)



