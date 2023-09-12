# Exploratory Testing (ET testing)

_We will not discuss about the advantages / disadvantage of ET testing here (you can easily crawl the web for answers)_


### Anatomy of an ET test 

[1] Charter 

The charter serves as the direction for the tester. 

This will be a short paragraph or description on what will be explored. 


[2] Insight 

These are discoveries that the tester will make while following the charter.



[3] Opportunity 

Opportunity are scenarios / discoveries made (recorded as part of Insight) while running the test. They may or may not be related to the Charter, and the tester need to decided whether they should spend time looking into them. Note that the time spent in Opportunity will contribute to Timebox (see stages of ET testing).



### Stages of ET testing 

Read the Charter[1]

Timebox / Design the test scenarios 
- Take some time to plan what you want to do - Setup will take time as well, so indicate that in the test result.
- Decide on the amount of time to be spent on the testing - note that this might have already been noted in the Charter. 

Setup 
- As per definition 
- Please take note of the following 
  - Test Harness (stubs/scripts)
  - Configuration or Server Hacks 

Execute the testing 

Record and Analyse the observations - Insight[2]
- Screenshots / Screen-recordings 
- Record all the steps or activities you have done 
- Be prepared to log bugs later, so capture all the necessary logs / reproduction steps 

Charter vs. Opportunity[3]
- Decide whether to continue down the "Charter", or spend some time to look into "Opportunity"
  - Opportunity refers to UNEXPCETED OPPORTUNITIES that are taken during the ET session, not defined in the Charter 

Closing 
- Discuss and Log bugs 