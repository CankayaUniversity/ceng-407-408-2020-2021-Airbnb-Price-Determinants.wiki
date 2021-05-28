# 1.    INTRODUCTION

   

## 1.1 Version Control


 | Version No          | Description Of Changes            |  Date   |
 | ------------- | --------------------------------------- |---------
 | 1.0  | First Version                      |March 22,2021
 |   |              |



## 1.2 Overwiev

  This document is for testing the working product of Airbnb Price Determinants application functionality.
Detailed explanations for these tests will be shared in the following sections of the document. These
sections are generally as follows:
* Features To Be Tested
* Features Not To Be Tested
* Item Pass/Fail Criteria
* Test Design Specifications
* Detailed Test Cases


## 1.3 Scope
This test plan only covers features specified in the SRS and SDD documentation created for the Airbnb
Price Determinants platform. Therefore, all test scenarios will be covered in detail in this document.


## 1.4 Terminology
| Acronym          | Definition                             |
 | ------------- | --------------------------------------- |
 | SDD  | Software Design Description                      |
 | SRS  | Software Requirements Specification              |

 


# 2.	FEATURES TO BE TESTED
In this project, the price determination page, which is the main purpose of the application, should be
tested in detail.


## 2.1	Price Determination
In order to get the price on this page correctly, the textboxes and combo boxes with the necessary features
should be controlled. The scenarios that may occur for these controls are discussed in the test cases
section.



# 3.  FEATURES NOT TO BE TESTED
There is no need for detailed testing of sections other than the price determination page in the application.
Because these pages do not directly affect pricing, they only provide the general flow of the platform.
These sections are as follows:
* Home Page
* About Us




# 4.	ITEM PASS/FAIL CRITERIA
If the model behind the project works correctly; If it gives the outputs specified in SRS and SDD, the test
will be passed successfully. But if this does not work according to SRS and SDD, the test will fail.


## 4.1 Exit Criteria
The conditions required for the platform to be considered successful or unsuccessful during the test phase
will be as follows:
* 100% of test scenarios must be executed
* Must pass 95% of test scenarios
* All High and Medium Priority test cases are deemed passed
* All low priority test cases are deemed unsuccessful




# 5.	REFERENCES
[1] CENG407_202002_SRS_V1.0, November 05, 2020

[2] CENG407_202002_SDD_V1.0, December 25, 2020




# 6.	TEST DESIGN SPECIFICATIONS
Test design specifications for the sections specified in Features To Be Tested will be written as follows.

## 6.1  Price Determination (PD)

## 6.1.1 Subfeatures to be tested
## 6.1.1.1 House Type (PD.HT)
With this subfeature, the users can select that the room where they will welcome their guests is the entire house or the entire apartment to get the estimated
price.
## 6.1.1.1.1 Room Type (PD.HT.RT)
With this subfeature, the users select whether the room to accommodate their guests is a shared room or a private room to get the estimated price.
## 6.1.1.2 Neighborhood (PD.ND)
With this subfeature, the user can select which neighborhood of Istanbul the house is located in to get the estimated price.
## 6.1.1.3 Bathrooms (PD.BA)
With this subfeature, the users can select how many bathrooms they have in their residence to get the estimated price.
## 6.1.1.4 Bedrooms (PD.BE)
With this subfeature, the users can select how many bedrooms they have in their residence to get the estimated price.

 





## 6.1.2   Test Cases
Here list all the related test cases for this feature
| TC ID| Requirements| Priority| Scenario Description| 
 | -------| ----------------|---------|----------------------- |
 | PD.HT | 6.1 | High | Select house type which is the entire house or the entire apartment |
 | PD.HT.RT| 6.1 | High | If room is selected in house type, Select room type which is shared or private room  | 
 | PD.ND | 6.1 | High | Select neighborhood of İstanbul which is the house is located in |
 | PD.BA | 6.1 | High | Select number of bathrooms in the house |
| PD.BE | 6.1 | High | Select number of bedrooms in the house |

# 7.	Detailed Test Cases

## 7.1   PD.HT


 | TC_ID          | PD.HT            |  
 | ------------- | --------------------------------------- |
 | Purpose  | Select House Type  |                     
 |  Requirements  |6.1 | 
 |  Priority      | High | 
 | Estimated Time Need | 10-15 Second | 
 |  Dependency | The simulation is executed | 
 |  Setup         | No setup installation needed | 
 |  Procedure    | Select house type from house type check box | 
 | Cleanup        | No cleanup function | 


## 7.2  PD.HT.RT
 | TC_ID          | PD.HT.RT            |  
 | ------------- | --------------------------------------- |
 | Purpose  | Select Room Type  |                     
 |  Requirements  |6.1 | 
 |  Priority      | High | 
 | Estimated Time Need | 10-15 Second | 
 |  Dependency | The simulation is executed | 
 |  Setup         | No setup installation needed | 
 |  Procedure    | Select room type from room type check box. | 
 | Cleanup        | No cleanup function | 

## 7.3  PD.ND
| TC_ID          | PD.ND            |
 | ------------- | --------------------------------------- |
 | Purpose  | Select  Neighborhood  |
 |  Requirements  |6.1 | 
 |  Priority      | High | 
 | Estimated Time Need | 10-15 Second | 
 |  Dependency | The simulation is executed | 
 |  Setup         | No setup installation needed | 
 |  Procedure    | Select the neighborhood from Neighborhood drop down menu | 
 | Cleanup        | No cleanup function |

## 7.4   PD.BA

| TC_ID          | PD.BA            |
 | ------------- | --------------------------------------- |
 | Purpose  | Select  number of bathrooms  |
 |  Requirements  |6.1 | 
 |  Priority      | High | 
 | Estimated Time Need | 10-15 Second | 
 |  Dependency | The simulation is executed | 
 |  Setup         | No setup installation needed | 
 |  Procedure    | Select the  number of bathrooms from the check box | 
 | Cleanup        | No cleanup function |

## 7.5 PD.BE
| TC_ID          | PD.BE           |
 | ------------- | --------------------------------------- |
 | Purpose  | Select  Neighborhood  |
 |  Requirements  |6.1 | 
 |  Priority      | High | 
 | Estimated Time Need | 10-15 Second | 
 |  Dependency | The simulation is executed | 
 |  Setup         | No setup installation needed | 
 |  Procedure    | Select the number of bedrooms from the check box. | 
 | Cleanup        | No cleanup function |

## 7.6 EP.SP
 | TC_ID          | EP.SP            |
 | ------------- | --------------------------------------- |
 | Purpose  | See estimated price  |
 |  Requirements  |6.2 | 
 |  Priority      | High | 
 | Estimated Time Need | 20-25 Second | 
 |  Dependency | The simulation is executed | 
 |  Setup         | No setup installation needed | 
 |  Procedure    | See the estimated price in screen | 
 | Cleanup        | Go back previous page |

# 8.Test Results
## 8.1 Individual Test Results

| TC ID| Priority| Date Run| Result|Explanation|
| -------| ------|---------|----------|------------ |
| PD.HT  | H | 19.05.2021|Pass|The user can select the house type.|
| PD.HT.RT| H | 19.05.2021|Pass|The user can select the room type.|
| PD.ND  | H | 19.05.2021|Pass|The user can select the neighborhood.|
| PD.BA  | H | 19.05.2021|Pass|The user can select the number of bedrooms.|
| PD.BE | H | 19.05.2021|Pass|The user can select the number of bathrooms.|
| EP:SP  | H | 19.05.2021|Pass|The user can see the estimated price for their house.|

_**Table 1:**_ _Test Results Table_

## 8.2 Summary of Test Results:
| Priority| Number of TCs| Executed |Passed|
| -------| ----------------|---------|----------------------- |
| H | 6 | 39|39|
| M| 0 | 0|0|
| L | 0 | 0|0|
| Total | 6 | 39|39|

_**Table 2:**_ _Table of Summary of Test Results_

We have executed test cases and 39 test cases(for every neighborhood in İstanbul) are passed. Also, 39 high-priority test cases are passed. Exit criteria are met.

## 8.3 Summary of Test Results:
| Criteria| Met or Not| 
| -------| ----------------|
| 100% of the test cases are executed. | M |
| 100% of the test cases passed.| M | 
| 100% of High Priority test cases passed| M | 
| No high priority or severe bugs are left outstanding. | M |

_**Table 3:**_ _Table of Summary of Test Results_ 

We have executed all test cases and 100% of test cases are passed. Also, 100% of high-priority test cases are passed. Exit criteria are met.
