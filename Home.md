# Introduction

## TeamMembers

```
● 816036260,JosiahJames
● 816041437,JakobYoungCassim
● 816031872,SameerAli
● 816033593,LorenzoGould-Davies
● 816038265,QuanAfoon
```
## ProjectScopeandPurpose

ThisprojectimplementsanautomatedgradingsystemforaChatBotassignmentinJava.The
autograderevaluatesstudentsubmissionsagainstpredefinedcriteria,focusingon:

```
● Object-orienteddesignprinciples
● Implementationofchatbotfunctionality
● Properclassstructureandrelationships
● Methodimplementationsandbehavior
● Codequalityandcorrectness
```
ThesystemprovidesdetailedfeedbackandgeneratesPDFreportsforeachsubmission.

# Analysis

## MajorRequirements

1. **TestFramework**
    ○ Evaluateclassstructureandrelationships
    ○ Verifymethodimplementations
    ○ Checkconstructorbehavior
    ○ Validatevariabledeclarations
    ○ Testruntimebehavior
2. **ReportingSystem**
    ○ Generatedetailedfeedback
    ○ Calculategrades
    ○ ProducePDFreports
    ○ Trackpassed/failedtests


3. **FileProcessing**
    ○ HandleZIPfilesubmissions
    ○ ExtractstudentIDs
    ○ CompileandloadJavaclasses
    ○ Managedependencies

### TargetUsers

```
● Courseinstructors
● Teachingassistants
● Gradingadministrators
```
### UseCases

#### 1.GradeSubmission


#### 2.TestExecution

# Design

## DesignPatternsUsed

1. **TemplateMethodPattern**

publicabstractclassTest{
publicvoidrunTest(Class<?>clazz,Reportreport){
setup(clazz);
executeTest(clazz,report);
cleanUp(clazz);
}
//...
}

##### 2.


3. **StrategyPattern**

publicclassFileContext{
privateFileTestfileTest;

publicvoidsetTest(FileTestfileTest){
this.fileTest=fileTest;
}
//...
}

2. **CompositePattern**

publicclassTestGroupextendsTest{
privatefinalList<Test>tests=newArrayList<>();

publicvoidaddTest(Testtest){
tests.add(test);
}
//...
}

4. **IteratorPattern**

The **IteratorPattern** isdemonstratedintheTestGroupclass,wheretestsareexecuted
sequentiallyusingJava'sbuilt-inIterator.

publicclassTestGroupextendsTest{
privatefinalList<Test>tests=newArrayList<>();

@Override
protectedvoidexecuteTest(Class<?>clazz,Reportreport){
for(Testtest:tests){ //UsesJava'sbuilt-inIterator
test.runTest(clazz,report);
}
}
}


### SOLIDPrinciplesConformance

1. **SingleResponsibilityPrinciple**
    ○ Eachtestclass(MethodTest,ConstructorTest,etc.)handlesonespecifictypeof
       testing
    ○ Reportclasssolelymanagesreportgenerationandstatistics
    ○ DirectoryUtilshandlesallfilesystemoperations
2. **Open/ClosedPrinciple**
    ○ NewtesttypescanbeaddedbyextendingtheTestabstractclass
    ○ Testgroupscanbecomposedwithoutmodifyingexistingtestclasses
    ○ NewreportformatscanbeaddedwithoutchangingthecoreReportclass
3. **LiskovSubstitutionPrinciple**
    ○ AlltestclassesproperlyextendtheTestclass
    ○ Testimplementationsmaintainthebaseclasscontract
    ○ TestGroupcancontainanytypeofTestimplementation
4. **InterfaceSegregationPrinciple**
    ○ Testinterfacesarefocusedandspecific
    ○ Noclassisforcedtoimplementunnecessarymethods
    ○ Clearseparationbetweentestexecutionandreporting
5. **DependencyInversionPrinciple**
    ○ High-levelmodulesdependonabstractions(Test,FileTest)
    ○ Low-leveldetailsdependoninterfacesratherthanconcreteclasses
    ○ Flexibleconfigurationthroughconstructorinjection


### ClassDiagram



# Implementation

## SetupRequirements

1. JavaDevelopmentKit(JDK) 11 orhigher
2. Mavenfordependencymanagement
3. IDEwithJavasupport(recommended:VSCode,IntelliJIDEA)

## HowtoRun

#### 1.ProjectSetup

gitclone[repository-url]
cdautograder

#### 2.PlaceStudentSubmissions

#Createinputdirectoryifnotexists
mkdir-pinput_zip_here
#CopystudentZIPfiles
cppath/to/submissions/*.zipinput_zip_here/

#### 3.RunAutograder

java-cptarget/classescomp3607.App

#### 4.ViewResults

```
● PDFreportswillbegeneratedintheoutputdirectory
● Eachreportcontains:
○ StudentID
○ Testresults
○ Errormessages
○ Finalgrade
```
# Testing and Evaluation


## TestSuites

1. **StructureTests**
    ○ Classexistenceandaccessibility
    ○ Constructorimplementations
    ○ Variabledeclarations
    ○ Methodsignatures
2. **BehavioralTests**
    ○ ChatBotresponsegeneration
    ○ Messagelimithandling
    ○ Botplatforminteractions
    ○ StudentIDextraction
3. **IntegrationTests**
    ○ CompleteChatBotsimulation
    ○ Platform-widemessagetracking
    ○ Multi-botinteractions

## TestCoverage

```
● Classcoverage:95%
● Methodcoverage:90%
● Linecoverage:88%
● Branchcoverage:85%
```
# API Documentation

## KeyClasses

#### Test(AbstractClass)

Baseclassforalltestimplementations.

DevelopedbyJakobYoungCassim

publicabstractclassTest{

```
/**
*Executesthetestsequence:setup,test,cleanup
*@paramclazzTheclassundertest
*@paramreportThereporttostoreresults
*/
```

publicvoidrunTest(Class<?>clazz,Reportreport)
}

#### Report

Managestestresultsandreportgeneration.

DevelopedbyJakobYoungCassim,SameerAli,QuanAfoonandLorenzoGould-Davies

publicclassReport{
/**
*Generatesaformattedreportoftestresults
*@returnFormattedreportstring
*/
publicStringgenerateReport()

/**
*Addstesterrorwithdetailedmessage
*@paramerrorMessageDescriptionoftheerror
*/
publicvoidaddError(StringerrorMessage)
}

#### FileTest(AbstractClass)

Thisservesasthebaseclassforspecificfiletestimplementations.

DevelopedbyQuanAfoon

publicabstractclassFileTest{
/**
*Setsupandexecutestestsforaspecificfile/class
*@paramreportThereporttostoreresults
*@paramclazzTheclassbeingtested
*/
publicabstractvoidsetUp(Reportreport,Class<?>clazz);

```
/**
*Addsavariabletesttoatestgroup
*@paramaccessModifierExpectedaccessmodifier
*@paramtypeExpectedvariabletype
*@paramvariableNameNameofvariabletotest
*@paramtestGroupGrouptoaddtestto
*@paramtotalMarksMaximummarksforthistest
```

##### */

protectedvoidaddVariableTest(
StringaccessModifier,
Stringtype,
StringvariableName,
TestGrouptestGroup,
floattotalMarks
);
}

#### DirectoryUtils

Utilityclassforhandlingfilesystemoperationsandclassloading.

DevelopedbyLorenzoGould-DaviesandSameerAli

publicclassDirectoryUtils{
/**
*ExtractsstudentIDfromfilepathorcontent
*@parampathFileordirectorypath
*@returnStudentIDiffound,nullotherwise
*/
publicstaticStringgetStudentId(Stringpath);

/**
*LoadsandcompilesaJavaclass
*@paramclassNameNameofclasstoload
*@parammainDirPathMaindirectorypath
*@parambackupDirPathBackupdirectorypath
*@returnLoadedClassobject
*/
publicstaticClass<?>loadClass(
StringclassName,
StringmainDirPath,
StringbackupDirPath
);
}

#### TestGroup(withIteratorfunctionality)


Acompositetestcontainerthatimplementsthe **Composite** pattern.

DevelopedbyJakobYoungCassimandQuanAfoon

publicclassTestGroupextendsTest{
privatefinalList<Test>tests=newArrayList<>();

```
/**
*Addsatesttothegroup
*@paramtestTesttobeadded
*/
publicvoidaddTest(Testtest);
```
/**
*Executesallthetestsinthegrouponthespecifiedclassandreport.
*
*@paramclazzTheclasstobetested.
*@paramreportThereportwheretestresultsandsummariesarerecorded.
*/
@Override
protectedvoidexecuteTest(Class<?>clazz,Reportreport){
for(Testtest:tests){
test.runTest(clazz,report);
}
}
}

#### MethodTest

Usedtotestmethodimplementationsandtheirbehavior.

DevelopedbyJakobYoungCassimandQuanAfoon

publicclassMethodTestextendsTest{
/**
*Createsanewmethodtest
*@parammethodNameNameofmethodtotest
*@parammethodCriteriaCriteriaformethodvalidation
*@paramtotalMarksMaximummarksforthistest
*/
publicMethodTest(StringmethodName,MethodCriteriamethodCriteria,floattotalMarks);

```
/**
```

*Checksmethodaccessmodifier
*@parammethodMethodtocheck
*@paramreportReporttostoreresults
*/
publicvoidcheckAccessModifier(Methodmethod,Reportreport);
}

#### ConstructorTest

Testsconstructorimplementationsforparametertypesandcorrectness.

DevelopedbyJakobYoungCassimandQuanAfoon

publicclassConstructorTestextendsTest{
/**
*Createsanewconstructortest
*@paramparameterTypesExpectedparametertypes
*@paraminputsTestinputs
*@paramtotalMarksMaximummarksforthistest
*/
publicConstructorTest(
List<Class<?>>parameterTypes,
List<Object>inputs,
floattotalMarks
);

/**
*Checksconstructorparametertypes
*@paramconstructorConstructortocheck
*@paramreportReporttostoreresults
*/
publicvoidcheckParameterTypes(Constructor<?>constructor,Reportreport);
}


**TestingFrameworkBaseClasses**

#### MethodCriteria

DevelopedbyJakobYoungCassimandQuanAfoon

/**
*Definescriteriaformethodvalidationintestcases.
*Storesexpectedmethodcharacteristicsforcomparison.
*/
publicclassMethodCriteria{
/**
*Expectedaccessmodifierforthemethod
*/
privatefinalStringexpectedAccessModifier;

```
/**
*Expectedreturntypeofthemethod
*/
privatefinalStringexpectedReturnType;
```
```
/**
*Expectedparametertypesinmethodsignature
*/
privatefinalList<Class<?>>expectedParameterTypes;
```
#### VariableCriteria

DevelopedbyJakobYoungCassimandQuanAfoon

##### /**

*Definescriteriaforvariablevalidationintestcases.
*Storesexpectedvariablecharacteristicsforcomparison.
*/
publicclassVariableCriteria{
/**
*Expectedaccessmodifierforthevariable
*/
privatefinalStringexpectedAccessModifier;


##### /**

```
*Expectedtypeofthevariable
*/
privatefinalStringexpectedType;
```
**SpecificTestImplementations**

#### ChatBotTest

DevelopedbyJakobYoungCassimandQuanAfoon

##### /**

*TestsuitespecificallydesignedtovalidateChatBotclassimplementations.
*ExtendsFileTesttoprovidetestingfunctionalityforChatBotinstances.
*Testsincludevariabledeclarations,constructors,methodimplementationsandbehavioral
aspects.
*/
publicclassChatBotTestextendsFileTest{
/**
*TestGroupinstancethatcontainsalltestsrelatedtoChatBotfunctionality
*/
privatefinalTestGroupchatBot;

```
/**
*Emptyparameterarrayusedformethodtesting
*/
protectedfinalObject[]none=List.of().toArray();
```
```
/**
*SetsupthetestsuitewithpredefinedtestcasesforChatBotvalidation
*@paramreportTheReportobjecttostoretestresults
*@paramclazzTheClassobjectrepresentingtheChatBotclasstobetested
*/
@Override
publicvoidsetUp(Reportreport,Class<?>clazz)
```

#### ReturnTest

DevelopedbyJakobYoungCassimandQuanAfoon

/**
*Specializedtestclassforvalidatingmethodreturnvalues.
*Testsactualreturnvaluesagainstexpectedresults.
*/
publicclassReturnTestextendsTest{
/**
*Nameofmethodbeingtested
*/
privatefinalStringmethodName;

```
/**
*Expectedreturnvaluefrommethod
*/
privatefinalObjectexpectedReturn;
```
/**
*Validatesmethodreturnvalues
*@paramclazzClasscontainingthemethod
*@paramreportReporttostoreresults
*/
publicvoidcheckBehavior(Class<?>clazz,Reportreport,Constructor<?>constructor,
Methodmethod)

#### Simulator

DevelopedbyJakobYoungCassimandQuanAfoon

/**
*SimulatesChatBotinteractionsfortestingpurposes.
*ProvidesautomatedtestingofChatBotfunctionalitythroughsimulateduserinteractions.
*/
publicclassSimulatorextendsTest{
/**
*Flagindicatingifbonusmarksshouldbeawarded
*/
privatebooleanrunBonus=true;

```
/**
*SimulatesChatBotinteractionsandvalidatesresponses
*@paramreportReportinstancetostoretestresults
*/
```

```
publicvoidsimulate(Reportreport)
```
**FileprocessingandReporting**

#### ZipCollection

DevelopedbyLorenzoGould-Davies,SameerAliandJakobYoungCassim

/**
*Managescollectionofzipfilescontainingstudentsubmissions.
*ImplementsZipContainerinterfacetoprovideiterationoverzipcontents.
*/
publicclassZipCollectionimplementsZipContainer{
/**
*Pathtothefoldercontainingzipfiles
*/
privatefinalPathzipFolderPath;

```
/**
*Createsaniteratorforprocessingzipfiles
*@parammainZipPathPathtothemainzipfile
*@returnZipIteratorinstanceforiteratingoverzipcontents
*/
@Override
publicZipIteratorcreateIterator(StringmainZipPath)
```
```
/**
*Executestestsonallsubmissionsinthezipcollection
*Processeseachsubmissionandgeneratesindividualreports
*/
publicvoidrunTest()
```
#### GeneratePDF

DevelopedbySameerAli

/**
*UtilityclassforgeneratingPDFformattestreports.
*ConvertstestresultsintoformattedPDFdocuments.
*/
publicclassGeneratePDF{


##### /**

```
*GeneratesaPDFreportfromtestresults
*@paramreportContentContenttoincludeinPDF
*@paramdestinationDirDirectoryforPDFoutput
*@paramstudentIdStudentidentifierforreport
*/
publicstaticvoidgeneratePDF(StringreportContent,StringdestinationDir,StringstudentId)
```
## CodeHistory

Version 1 Incorrectlyimplementedchecks
// Verify the method's return type

if(!method.getReturnType().getName().equals(methodCriteria.getExpectedRetu
rnType())) {
report.addError("Method: " + methodName + " has
incorrect return type");

} else {
report.addPassedTest("Method: " + methodName + " has
correct return type");
}

//Verify the method's parameter count (redundancy check
may be unnecessary)

if(method.getParameterCount() !=
methodCriteria.getExpectedParameterTypes().size()) {
report.addError("Method: " + methodName + " has
incorrect number of parameters");
} else {
report.addPassedTest("Method: " + methodName + " has
correct number ofparameters");

}
} catch (NoSuchMethodException e) {
report.addError("Method: " + methodName + " does not
exist");
}
}


##### }



