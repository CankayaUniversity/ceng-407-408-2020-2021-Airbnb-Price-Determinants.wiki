
# 1.	INTRODUCTION

## 1.1	Purpose

  The purpose of this document is to explain the Airbnb pricing platform. This platform will prepare an accurate pricing policy for Airbnb hosts. In this document, the necessary explanations and models will be presented in detail for a better understanding of the project. Additionally, in these models, the features of the users who can access the platform will be explained.


## 1.2	Scope of Project

  Airbnb is a platform where homes can be shared for travelers who prefer short-term accommodation and home to the hotel. Airbnb is different from other types of accommodation due to its structure. This is why Airbnb pricing strategy requires different approaches. Different methods are used in this pricing strategy. This situation differs from country to country, from city to city, and even in regions within the same city. 
      There are many factors for pricing policy. When we look at the literature studies on this subject, different effects of the factors on pricing policies are observed. For example, some factors have a great effect on price determination, while some do not have a positive or negative effect. Some are still up for debate. 
      The aim of this project is to develop a necessary subsidiary platform for Airbnb that can help with the difficulties that arise in the price determination policy mentioned above. Therefore, this platform can be easily used by Airbnb hosts.

## 1.3	Glossary
| Name  | Description |
| ------------- | ------------- | 
| Host | People sharing their home on the Airbnb platform |
| MSSQL | Microsoft SQL Server |
| Php | Hypertext Preprocessor |

## 1.4  References

* [1] IEEE Recommended Practice for Software Design Descriptions.
* [2] IEEE Recommended Practice for Software Requirements Specifications.
* [3] IEEE Standard for Software Project Management Plans

## 1.5  Overview of the Document
This document is arranged according to the IEEE Recommended Practice for Software Requirements Specifications [2]. 
The second part contains a general description of the project. Also, product perspective, the user characteristic, constraints, assumptions and dependencies, and apportioning of requirements sections are included. 
In the third part, there are external interface requirements, functional requirements, performance requirements, software system attributes, and design constraints.


# 2.OVERALL DESCRIPTION
 In this section, the main factors and requirements affecting the project will be described. In order to understand these requirements easily, this section of the SRS will provide the necessary background. More detailed definitions will be included in the third section of the SRS.

## 2.1 Product Perspective

  First of all, the necessary data will be obtained from Airbnb's official site for the Airbnb price determination platform that we will create. Later, this data will be classified according to price determination factors and an auxiliary platform will be developed that will determine the price through an appropriate model.

## 2.1.1 Development Methodology

  While developing our project, we tried to use Scrum, an agile software development methodology. Basically, our work in this direction is compatible with the Waterfall model, which is one of the software development models. For this, we first conducted a literature review. Then, we will carry out the Software Requirements Specification and Software Design Document processes that provide the documentation required for the development of the project. After these stages, we will make the project a usable platform, so that the operation of the project will proceed more systematically.
Thanks to the regular meetings held every week with our team and our advisor, we draw up plans and ensure the systematic progress of our project by taking the deadline into consideration.   

## 2.2	User Characteristics

### 2.2.1 Host

* This type of user is the person who will benefit from the platform.
* Host will be able to filter according to the price determination features on the platform.
* Host will be able to do price research in accordance with price determination features.
* Host will be able to get the most optimized Airbnb price.

### 2.2.2 Admin

* Admin will be able to enter price determination features on the platform.
* Admin will be able to access the database.
* The admin user type will be able to change the interface of the platform.



## 2.3	Constraints
* There are two types of users on the platform, host, and admin. The host is the person who can use this platform and the admin is the person who can manage the platform.
* The types of housing where this platform can be used are detached houses, apartments, or just a room. When the single room option is selected among the housing types, the issue of whether it can be shared or not is limited.
* There are also restrictions on price determination, which will be determined by the following features. Distance to the supermarket, shopping mall, city center, vehicles, hospital.


## 2.4	Assumptions and Dependencies

  Any user with the appropriate hardware and software specified in the requirements specification which is the third section can use the platform.

## 2.5	Apportioning of Requirements

  The database used by the Airbnb price determination platform we have created is dynamic and can be updated. Meanly, the platform can be a source of inspiration for future studies.

# 3.	REQUIREMENTS SPECIFICATION

## 3.1	External Interfaces

### 3.1.1  User Interfaces
This system will be able to work actively on all platforms with python 3.6 installed. In the interface of this system, which has two types of users, the Host who is the first user, can select the room type, if it is a home-type room, it can also select the room type, add the distance information to the hospital / public transport/ supermarket/ city center/ pharmacies/ shopping mall / restaurants / touristic attractions, and finally can see the estimated house rental price. Admins who are the second user can edit the system.
### 3.1.2  Hardware Interfaces 
The computer to be used for this system should be on a minimum 32 bit based. Also, this system is usable for all operating systems.	
### 3.1.3  Software Interfaces 
The computer to be used for this system must contain Anaconda for Python and MSSQL.	
### 3.1.4  Communication Interfaces 
Internet connection is required to operate the system.	
## 3.2	Functional Requirements

![Figure 1 System Flow Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Airbnb-Price-Determinants/blob/main/Figure1_system_flow_diagram.png)

The system flow diagram of the machine learning model that will work for price determination on this platform is as in Figure 1. Accordingly, data from Airbnb is primarily divided into train and test. It then uses the data reserved for training to develop the model. Test data are used to observe the prediction performance of this model. The model can be used if it gives satisfactory estimates, and if it does not, the model should be developed again.
### 3.2.1 Profile Management Use Case

**Use Case:**
* Start 
* Login as Admin
* Edit
* Exit

**Diagram:**

![Figure 2 Profile Management Use Case](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Airbnb-Price-Determinants/blob/main/Untitled%20Diagram%20(13).jpg?raw=true)
 
		

**Brief Description:**
The Profile Management Diagram describes the basic operations for Host and Admin that they will use in the system. It uses common Exit operation as Host and Admin. The host can enter the system without Login but Admin should log in system with her/him passwords. Also, Admin has Edit authority.

**Initial Step-by-Step Description:**
* Host can enter the system without Login.
* Admin should log in to the system with their own password.
* Admin and Host can exit the system unconditionally.


## 3.2.2	Host Use Case
**Use Case:**
* Select house type
* Select room type
* Enter public transport information
* Enter supermarket information
* Enter hospital information
* Enter city center information
* Enter pharmacies information
* Enter restaurants information
* Enter shopping mall information
* Enter touristic attractions information  
* See price

**Diagram:**
 
![Figure 3 Host Use Case](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Airbnb-Price-Determinants/blob/main/SRS_HostUC.png)

**Brief Description:**
The Host Use Case Diagram explains the operations that hosts can do. First of all, the hosts should reach this created platform via any internet browser. Hosts should add information about public transportation/hospital/supermarket/city center/pharmacies/shopping mall /restaurants /touristic attractions to use the price determinant to the system. In addition to these, they should choose the House type and then choose the room type if it is a home-type room. After entering this information, the host will see the price, which is a numerical value that the Airbnb pricing platform will give it.

According to the researches in the literature, Airbnb price determinants vary considerably according to many situations. However, the information entered by the host in the use case for this platform is chosen in this way especially because it is the basic price determination criteria that can fit many situations.



## Initial Step-by-Step Description:
* Host should select their house type. There are three options for this, detached house, apartment, and room.
* If the Host selects the room, They should choose their room type. The room which is selected can be a shared room or nonshared.
* The Host should enter the information of distance to public transport. The host should enter an integer value for distance to bus or subway stops such as 200 mt.
* The Host should enter the information of distance to the hospital. The host should enter an integer value for distance to any hospital such as 300 mt.
* The Host should enter the information of distance to supermarket. The host should enter an integer value for distance to any supermarket such as 400 mt.
* The Host should enter the information of distance to the city center. The host should enter an integer value for distance such as 500 mt.
* The Host should enter the information of distance to the pharmacies. The host should enter an integer value for distance to pharmacies such as 200 mt.
* The Host should enter the information of distance to the shopping mall. The host should enter an integer value for distance to the shopping mall such as 300 mt.
* The Host should enter the information of distance to the restaurants. The host should enter an integer value for distance to a restaurant such as 100 mt.
* The Host should enter the information of distance to the touristic attractions. The host should enter an integer value for distance to any toristic attraction such as 50 mt.
* After entering this information and select house type, They can see their estimated house rent price value.



## 3.3	Performance Requirements
Airbnb price is a determinant web application. There is no need for a specific system to run this application, minimum conditions will be sufficient. For example, the processor must be at least an Intel® Core ™ i3 processor or AMD Phenom X4. The operating system used must be Linux, macOS, or Windows.

## 3.4	Design Constraints
In addition to the Constraints section, This platform can be used by all web browsers. The data to be used for the price setting platform will be accurate data from Airbnb's official site. It can be used by all operating systems.


## 3.5  Software System Attributes
## 3.5.1 Portability
Data for this web application will be pulled from Airbnb via Python. The Anaconda resource containing IDEs that will allow us to easily develop Python will be used. Also, PHP and MSSQL will be used for the web development part.    

## 3.5.2 Maintainability
Since Airbnb is a platform that is constantly open to new data entry, the data that this application will use is updated depending on the data on Airbnb. There will be no change in the interface of the platform that will fundamentally affect the flow of the project, but the data used for price determination in the background should constantly change.
## 3.5.3 Usability
When using this application, the host should enter criteria such as distance to public transportation, distance to the city center, distance to the hospital, distance to the supermarket, and home type to determine the price of the house. Besides, if the house type is a single room, it should also specify the criteria for shared or non-shared.

##  3.5.4 Adaptability
This platform works in integration with data on Airbnb. Therefore, as data on Airbnb may change over time, the prices set by the platform may change accordingly.

## 3.5.5 Scalability
The criteria used by the system for the price determinant are sufficient for now, but these criteria can be increased according to the demands of the users.

# 4.REFERENCES
***

* [1] Yuanhang Luo (royluo), Xuanyu Zhou (xuanyu98), Yulian Zhou (zhouyl). Predicting Airbnb Listing Price Across Different Cities. December 14, 2019
* [2] IEEE Recommended Practice for Software Design Descriptions
* [3] IEEE Recommended Practice for Software Requirements Specifications
* [4] IEEE Standard for Software Project Management Plans
* [5] https://www.php.net/
* [6] https://www.microsoft.com/tr-tr/sql-server/sql-server-2019
* [7] https://www.draw.io


----

