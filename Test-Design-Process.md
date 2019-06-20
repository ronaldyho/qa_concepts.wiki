# Test Design

This technique combines the Gherkin, SSD and use of Specific Categories in test design. Going down sequentially will provide the tester with the necessary "framing of mind" to eventually create the right test cases for their purposes. 

The following are steps to perform Test Design. Testers are advised to proceed top down sequentially. 

- (1) Gathering of Business Requirements (BSR) 
- (1) Translation of BSR into Funtional Test Requirements (FTR) 
- (1) Drafting of Dynamic Models (DYM) 
  - (2) Finalise DYMs into Navigation Maps 
- (2) Drafting of Test Cases - Ready for Integration 
- (3) Finalizing of Test Cases - Ready for Regression 

The steps above are prefixed with numbers. This is what I am trying to achieve with the numbers :

- **(1)** Completion of these documents are enough for an Agile team to perform/complete **New Feature Testing** 
- **(2)** Completion of these documents are enough for a team that uses the Waterfall method, to perform/complete the **Testing Phase** 
- **(3)** Completion of everything will mean that the testing team ready for **Test Closure**  



# Definitions 



| Term                      | Short | Description                                                  |
| ------------------------- | ----- | ------------------------------------------------------------ |
| Business Requirements     | (BSR) | Provided by project / product management, translated from contracts and customers' requests |
| Feature Test Requirements | (FTR) | Translation of BSR into Gherkin format. The pros and cons of this format is discussed in other sites, but basically I pick them due to how well it can frame tester's state of mind into text that is (1) readable by anyone (2) easy to expand. |
| Dynamic Modelling         | (DYM) | Dynamic Models are basically UML. Examples of UML that we will be using are STATE DIAGRAMS and SEQUENCE DIAGRAMS. |
| Navigation Map/Chart      | (NAV) | This is a translation of DYM into Maps/Charts that can used for User Experience testing. The information in these maps will be used to confirm expected behaviour. In fact it can be used to confirm the expected behavior in various versions of the same software, if draft properly. |
| Test Cases                | (TC)  | Test Cases are official test documents. Two different docs are mentioned in this article.   <br /><br />Ready for Integration - In this state, the test cases are ready to be executed by the release test team.    <br /><br />Ready for Regression - In this state, much thought and deliberation has been made by the test designers to classify and include them into the regression test suite. In my world, regression test suites are ALL the applicable/practical tests that can be executed by the tester (for the product or feature - designer to decide). |

 

## Test Categories 

Here is one of the most important parts. 

The following Test Categories that testers must use, every step of the way. It helps them to wear multiple "hats" and reduce the likehood of missing out anything. 



## Techniques 

Pairwise / OATs … 

# Negative Testing 
Negative testing will be testing the system using negative data and showing how gracefully can it handle errors

This definition goes in 3 parts.   

| Description | Example |
| ------------- | ----------- |
| Firstly, you have a system | A login screen with password input field |
| Secondly, this system can only be interacted with in a certain way | The password input field can only accept any alphanumeric characters with a length of 4 to 10 |
| Thirdly, we now interact it in a way that the system will deem unacceptable, and we observe if something bad will happen | I try to input "1@3" and/or "hippopotamus" |

And that is Negative testing. Using back the same examples,
- If the system did not return an error message, but allow the incorrect action to go through, then it has FAILED the test.
- If the system handles the error with an error message on what should be done, then it has handled it GRACEFULLY.
- If the system crash and the user is unable to access the system again, then it is a CATASTROPHIC failure.

Having the system handling the errors gracefully is deem the best result (if the error is not the fault of the code).






> Swallows are birds representing freedom and a journey of success. Gherkin is a natural language and a "free" way for the tester to express his/her thoughts. The sequential process is liken to a journey which will lead to eventual success.