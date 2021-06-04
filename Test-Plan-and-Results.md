# 1.    INTRODUCTION

   

## 1.1 Version Control


 | Version No          | Description Of Changes            |  Date   |
 | ------------- | --------------------------------------- |---------
 | 1.0  | First Version                      |March 22,2021
 |  1.1 | Second Version            | May 28,2021
 |  1.2 | Third Version            | May 29,2021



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
## 6.1.1.4 Bedrooms (PD.BR)
With this subfeature, the users can select how many bedrooms they have in their residence to get the estimated price.
## 6.1.1.4 Bedrooms (PD.BE)
With this subfeature, the users can select how many beds they have in their residence to get the estimated price.



## 6.1.2   Test Cases
Here list all the related test cases for this feature
| TC ID| Requirements| Priority| Scenario Description| 
 | -------| ----------------|---------|----------------------- |
 | PD.HT | 6.1 | High | Select house type which is the entire house or the entire apartment |
 | PD.HT.RT| 6.1 | High | If the room is selected in house type, Select room type which is shared or private room  | 
 | PD.ND | 6.1 | High | Select neighborhood of İstanbul which is the house is located in |
 | PD.BA | 6.1 | High | Select number of bathrooms in the house |
| PD.BR | 6.1 | High | Select number of bedrooms in the house |
| PD.BE | 6.1 | High | Select number of beds in the house |

## 6.2  Estimated Price (EP)

## 6.2.1 Subfeatures to be tested
## 6.2.1.1 Get Price (EP.GP)
This subfeature calculates the price according to the other subfeatures such as house type, room type, neighborhood, bathrooms, bedrooms selected by the user.

## 6.2.2 Test Cases 
Here list all the related test cases for this feature

| TC ID| Requirements| Priority| Scenario Description| 
| -------| ----------------|---------|----------------------- |
| EP.GP | 6.2 | High | Calculate the price according to the other subfeatures. |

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


## 7.2  PD.RT
 | TC_ID          | PD.RT            |  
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

## 7.5 PD.BR
| TC_ID          | PD.BR           |
 | ------------- | --------------------------------------- |
 | Purpose  | Select  number of bedrooms  |
 |  Requirements  |6.1 | 
 |  Priority      | High | 
 | Estimated Time Need | 10-15 Second | 
 |  Dependency | The simulation is executed | 
 |  Setup         | No setup installation needed | 
 |  Procedure    | Select the number of bedrooms from the check box. | 
 | Cleanup        | No cleanup function |
## 7.6 PD.BE
| TC_ID          | PD.BE           |
 | ------------- | --------------------------------------- |
 | Purpose  | Select  number of beds  |
 |  Requirements  |6.1 | 
 |  Priority      | High | 
 | Estimated Time Need | 10-15 Second | 
 |  Dependency | The simulation is executed | 
 |  Setup         | No setup installation needed | 
 |  Procedure    | Select the number of bedrooms from the check box. | 
 | Cleanup        | No cleanup function |

## 7.7 EP.GP
 | TC_ID          | EP.GP            |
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
| PD.BA  | H | 19.05.2021|Pass|The user can select the number of bathrooms.|
| PD.BR  | H | 19.05.2021|Pass|The user can select the number of bedrooms.|
| PD.BE | H | 19.05.2021|Pass|The user can select the number of beds.|
| EP.GP  | H | 19.05.2021|Pass|The user can see the estimated price for their house.|



## 8.2 Summary of Test Results:
| Priority| Number of TCs| Executed |Passed|
| -------| ----------------|---------|----------------------- |
| H | 7 | 7|7|
| M| 0 | 0|0|
| L | 0 | 0|0|
| Total | 7 | 7|7|



We have executed 7 test cases and 6 test cases are passed. Also, 7 high-priority test cases are passed. Exit criteria are met.

## 8.3 Exit Criteria:
| Criteria| Met or Not| 
| -------| ----------------|
| 100% of the test cases are executed. | M |
| 100% of the test cases passed.| M | 
| 100% of High Priority test cases passed| M | 
| No high priority or severe bugs are left outstanding. | M |


We have executed all test cases and 100% of test cases are passed. Also, 100% of high-priority test cases are passed. Exit criteria are met.

## 8.4 Model Test Results:
The random forests (RF) approach which we used in our model training involves producing multiple regression trees, which are then combined to make a single consensus prediction for a given observation. We used the mean squared error (abbreviated MSE) as a measure of the prediction accuracy of the RF model.
For model training, 25% of the data set is reserved for testing and the rest for training. The feature selection process was applied to examine the effect of the features in the data set on the price. During this process, some of the features that had a low feature selection coefficient and were not suitable for the main purpose of the project were eliminated. In the elimination process, attention was paid to the continuous decrease of the mean squared error value in order to improve the estimation of the model.
Airbnb Istanbul dataset which we used in our model has 24519 samples(rows) and 74 features(columns) but There are too many null samples and unnecessary features. Because of that, we eliminated some of them to predict price correctly. Then, we had 65 features that have data inside.
With 65 features, Our mean squared error was equal to 580.419. This error represents the result of the comparison of test data and data from prediction. We tried to reduce errors with feature selection.

__Our 65 features before feature selection:__
['bathrooms_text', 'bedrooms','beds','price', 'Adalar', 'Arnavutkoy', 'Atasehir', 'Avcilar', 'Bagcilar', 'Bahcelievler', 'Bakirkoy', 'Basaksehir', 'Bayrampasa', 'Besiktas', 'Beykoz', 'Beylikduzu', 'Beyoglu','Buyukcekmece', 'Catalca', 'Cekmekoy', 'Esenler', 'Esenyurt', 'Eyup', 'Fatih','Gaziosmanpasa','Gungoren',’'Kadikoy','Kagithane','Kartal','Kucukcekmece','Maltepe','Pendik',’'Sancaktepe', 'Sariyer', 'Sile', 'Silivri', 'Sisli', 'Sultanbeyli', 'Sultangazi','Tuzla','Umraniye', 'Uskudar','Zeytinburnu', 'Entire apartment','Entire condominium', 'Entire house', 'Entire loft', 'Entire serviced apartment', 'Entire townhouse', 'Entire villa', 'Private room in apartment', 'Private room in bed and breakfast','Private room in condominium', 'Private room in house', 'Private room in serviced apartment', 'Private room in townhouse', 'Room in aparthotel', 'Room in boutique hotel', 'Room in hotel', 'Shared room in apartment', 'Hotel room','Entire home/apt', 'Hotel room', 'Private room', 'Shared room']

* In the first part of our model test, We had 65 features in the dataset and our mean squared error which comes from a comparison of test data and data from the prediction in the model was equal to 580.419. We dropped some unnecessary features which were in the range of coefficient of  0.0..- 0.00... In this range, There were 18 unnecessary feature, these are

| Name of Feature| Coefficient| 
| -------| ----------------|
| Atasehir| 0.080843 |
| Avcilar| 0.059768 | 
| Bagcilar| 0.040850 | 
|Bahcelievler | 0.048892 |
|Bakirkoy |0.079385 |
| Bayrampasa |0.010626 | 
| Beylikduzu |0.067246 | 
|Catalca|0.031474|
| Cekmekoy |0.031351|
| Esenler|0.007115| 
| Gaziosmanpasa|0.088927 | 
|Gungoren|0.004676|
| Kartal|0.050583|
| Pendik|0.031014| 
| Sancaktepe|0.017832| 
|Sultanbeyli|0.003509 |
| Sultangazi|0.004400|
| Tuzla|0.068309| 


After dropped these features, our mean squared error was equal to 573.014 and our new number of feature was equal to 47.

* In the second part of our model test, We had 47 features in the dataset and our mean squared error which comes from a comparison of test data and data from the prediction in the model was equal to 573.014. We dropped some unnecessary features which were in the range of coefficient of  0.1..- 0.2... In this range, There were 7 unnecessary feature, these are

| Name of Feature| Coefficient| 
| -------| ----------------|
|Entire loft 			|	0.085276|
|Entire condominium 		|	0.185649|
|Entire townhouse 		|	0.110871|
|Entire serviced apartment 	|	0.243123|
|Private room in condominium 	 |       0.212524|
|Private room in townhouse 	|	0.287370|
|Room in aparthotel 		|	0.211855|

After dropped these features, our mean squared error was equal to 566.866 and our new number of feature was equal to 40.

* In the third part of our model test, We had 40 features in the dataset and our mean squared error which comes from a comparison of test data and data from the prediction in the model was equal to 566.866. We dropped some unnecessary features which were in the range of coefficient of  0.2..- 0.3..-0.5.. In this range, There were 6 unnecessary feature, these are

| Name of Feature| Coefficient| 
| -------| ----------------|
|Private room in house 			|0.316958|
|Private room in serviced apartment 	|	0.269792|
|Shared room in apartment 		|	0.297676|
vHotel room 				|	0.389874|

After dropped these features, our mean squared error was equal to 566.566 and our new number of features was equal to 34.

* In the final part of our model test, We had 34 features in the dataset and our mean squared error which comes from a comparison of test data and data from the prediction in the model was equal to 566.566. We dropped the rest of the unnecessary features.

| Name of Feature| Coefficient| 
| -------| ----------------|
|Private room in bed and breakfast |	0.704659|
|Room in boutique hotel 	|		0.458505|
|Room in hotel			|	0.644327|

After dropped these features, our mean squared error was equal to 566.485 and our new number of features was equal to 32.

__Our 32 Features after feature selection:__
['bathrooms_text', 'bedrooms','beds', 'price', 'Adalar', 'Arnavutkoy', 'Basaksehir', 'Besiktas', 'Beykoz', 'Beyoglu', 'Buyukcekmece',  'Esenyurt', 'Eyup', 'Fatih', ’'Kadikoy', 'Kagithane', 'Kucukcekmece', 'Maltepe', 'Sariyer', 'Sile', 'Silivri', 'Sisli'', 'Umraniye', 'Uskudar', 'Zeytinburnu', 'Entire apartment', 'Entire house', 'Entire villa', 'Private room in apartment', 'Entire home/apt', 'Private room', 'Shared room']

So, we can show our all test parts in this table.

| Number of Test Process | Number of Features| Mean Squared Error value|Range of coefficient of features which dropped|Number of features after dropping|New Mean Squared Error value|
| -------| ----------------|---------------------|--------------------|-------------------|------------------|
|1      |65	|580.419|	0.0...-0.00...	|47|	        573.014|
|2	|47	|573.014|	0.1... -0.2...	|40|	        566.866|
|3	|40	|566.866|	0.2..-0.3..-0.5..|	34|	566.566|
|4	|34	|566.566|	   -|	   32|	                566.485|


Thanks to this feature selection, unnecessary features were eliminated. Important 32 features for prediction were used in the model. After feature selection with Random Forest, Mean Squared Error was reduced to 566.485 in our model.


