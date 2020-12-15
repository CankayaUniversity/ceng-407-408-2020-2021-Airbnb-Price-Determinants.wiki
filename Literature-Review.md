# Abstract
Airbnb is a worldwide house and property rental platform that provides short-term accommodation services to those who prefer houses to hotels. Airbnb is getting more popular day by day. The platform puts the responsibility of determining the price of the hosts. However, the prices are not determined randomly. Many features such as location, availability of public transportation, size of the rented house, the existence of shopping areas in the neighborhood and many more play a role in determining the price. In this project, the real data from the official site of Airbnb will be used to determine which attributes are the most decisive ones in determining the price. The model to be developed with this project is to provide an auxiliary service for homeowners to estimate the prices more accurately. To work more efficiently within the scope of this project, we are conducting extensive searches and investigations on machine learning, deep learning, and data mining, which are the applications of artificial intelligence.

Keywords: Airbnb, determining the price, machine learning, deep learning, data mining, artificial intelligence







# Öz

Airbnb, evi otele tercih edenlere kısa süreli konaklama hizmetleri sunan dünya çapında bir ev ve mülk kiralama platformudur. Airbnb gün geçtikçe daha popüler hale geliyor.Platform, ev sahiplerinin fiyatını belirleme sorumluluğunu üstlenir. Ancak fiyatlar tesadüfi olarak belirlenmez, aslında fiyatın belirlenmesinde konum, toplu taşıma kullanılabilirliği, kiralanan evin büyüklüğü, mahallede alışveriş alanlarının varlığı ve daha birçoğu gibi birçok özellik rol oynamaktadır. Bu projede Airbnb'nin resmi sitesinden alınan gerçek veriler, fiyatın belirlenmesinde hangi özelliklerin en belirleyici olduğunun belirlenmesinde kullanılacak. Bu proje ile geliştirilecek model, ev sahiplerinin tahmin etmeleri için yardımcı bir hizmet sağlamaktır. daha doğru fiyatlar. Bu proje kapsamında daha verimli çalışabilmek için yapay zekanın uygulamaları olan makine öğrenmesi, derin öğrenme ve veri madenciliği konularında kapsamlı araştırmalar ve araştırmalar yapıyoruz.

Anahtar Kelimeler: airbnb , fiyat belirleme , makine öğrenmesi , derin öğrenme , veri madenciliği , yapay zeka

# 1.Introduction

In recent years, people prefer to use platforms such as Airbnb, which determine the price according to the characteristics of the place they will stay, instead of fixed and generally high-priced hotels during their touristic trips and holidays. Although hosts can compare prices manually with other houses and they can determine a price for their house but this is not a healthy method. To get a more accurate result when determining the price, a prediction algorithm should be established according to the characteristics of the house. Features such as distance to public transportation (eg bus stops, subway), distance from the city center, detached house/apartment/room, if it is a room, it can be shared with another person or not are determined for more accurate price prediction. This article aims to develop an accurate price development model using machine learning, deep learning so that hosts can more easily price according to the features above.
Throughout this article, we analyzed the previous projects that have been worked on, the methods and algorithms used by these projects, and their correct working percentages, and we decided that regression was the best model for us.

# 2.Related Work
 In December 2018, V. Raul Perez-Sanchez and his team published an article about this subject. In their paper, they adopt a hedonic price model that is often used in market studies of heterogeneous goods. Their method is used for determining and quantifying the relation between Airbnb accommodation attributes and price. To estimate how these properties affect the price, the model is estimated using ordinary least squares-OLS, which adopts the known method of consecutive steps to select variables [1].

![1](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Airbnb-Price-Determinants/blob/main/407-1.png)

![1](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Airbnb-Price-Determinants/blob/main/407-2.png)

QRM allows modeling different conditional quantities of the dependent variable by overcoming the limitations of OLS models.
QRM can be defined using a multiple linear regression model:


![1](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Airbnb-Price-Determinants/blob/main/407-3.png)



![1](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Airbnb-Price-Determinants/blob/main/407-4.png)



Studies based on the hedonic regression model in 2019 examined pricing determinants from an algorithmic perspective.
For Airbnb pricing studies, researchers have examined past studies and defined some explanatory variables. The researchers used the semilogarithmic hedonic price model to observe the effect of these explanatory variables on the price [2].
The hedonic price model was improved by Rosen (1974) to measure the marginal effects of the properties of a product on the price. The function is defined below:

![1](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Airbnb-Price-Determinants/blob/main/figure.png)


The semilog form of hedonic price function was used in the studies, which is indicated as:
![1](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Airbnb-Price-Determinants/blob/main/figure2.png)


As a result, it has been determined from the application of this model that some of the explanatory variables have a great effect on the price, and some do not. On the other hand, some variables on the price are expected to be clarified in future studies as their results are not reached.
In this study covering the year 2020, a new approach type, Multiscale Geographically Weighted Regression (MGWR), was used in the regression model. The main idea in this model is to determine the Airbnb price by considering the spatial differences. Scales should have differences such as local and global depending on the spatial differences so that the pricing study can be done more accurately. According to MGWR, which is the model chosen to analyze in the study, a different scale should be applied to estimate the effect of each feature on the price, namely it's coefficient. The mathematical approach of this model is as follows: The here shows the different scale process applied to each feature (j) [3].
As a result of the application of this model, it has been observed that the scales applied to the features selected to examine the effect on pricing vary considerably according to the applied places, even if the same feature is applied.


# 3.Dataset and Features


## 3.1 Dataset
 
 
 A dataset is a collection of data. In the case of tabular data, a dataset corresponds to one or more database tables. Each column has a certain variable and each row has a specific record. We chose to use Kaggle datasets [referans] for Airbnb listings in Istanbul. Kaggle allows users to find and publish data sets, explore and build models in a web-based data-science environment. The Istanbul dataset contains a total of 15495 listings. We split the dataset into train: test with a ratio of 7:3 for the dataset. Our dataset contains 16 columns.

## 3.2 Features
 
 
Features are the main factor for price prediction. It should be informative to the user and relevant to the price. Because of that, we selected our features based on the important requirements for a guest. . For the host to get the most accurate price estimation, we determined the following features according to the guest needs:

* public transport: transportation is the most important problem for guests. Being close to the stop is an item that increases the price.
 
 
* city ​​center: Being close to the city center means being close to shopping malls and cafes. These are an interesting criterion for a tourist.

* hospital: health is the most important element in everyone's life. Proximity to the hospital in an emergency is a price-increasing criterion for a guest.

* market: food is one of the most necessities of daily life and a guest wants easy access to the market. Therefore, being close to the market is one of the price increasing features.

* house type: pricing must be made separately for each of detached house, apartment, or room.

* room type: if the guest is staying in a room, whether there is another guest in that room is also important for the price estimation.

#  4.Models and Algorithms

Machine learning tries to estimate the output values ​​as closely as possible according to the given inputs. Analyzes the input sets entered for this forecast. It establishes relationships between input values. The algorithms it uses optimize operations over time to improve performance and develop artificial intelligence.
In Supervised Machine Learning, the machine learning algorithm is built on a data set according to the given inputs and the desired output. The algorithm makes predictions and the algorithm works until the closest result is reached. Classification, Regression, and Prediction are models that work with controlled learning.
The classification model is used to create outputs and classify new observations with what algorithms learn from inputs. Data sets are used to determine target classes and to create conditions for boundaries. After the conditions are determined, the next step is to predict the target class or output.
The regression model focuses on one dependent and more than one independent variable. Makes output estimates based on these variables. The general purpose of the regression model is to think like a mathematical equation and make a y estimate that gives results according to x variables.
We can easily use Classification and Regression models for a price determinant system. Algorithms we can use depending on these methods:

 ## 4.1 Naive Bayes Algorithms
 The Naive Bayes algorithm is one of the most popular algorithms in machine learning. Its logic is based on Bayes' theory. The algorithm's attributes are independent and easy to implement. Big data entries can be scaled more easily in this algorithm.

## 4.2 Logistic Regression Algorithm
The logistic Regression algorithm is a very useful algorithm to understand the effect of multiple inputs on a single output. It focuses on binary classification. If the problem is multi-categorized, sequential logistic regression is applied. It is especially used in problems such as purchasing and credit analysis.

## 4.3 K Nearest Neighbors(KNN) Algorithm
The KNN algorithm predicts the probability that an input is a member of another set after the inputs are received and divided into sets. Someone sets data for reference which name is k and compares other data with this reference data k.

## 4.4 K Decision Tree Algorithm
In the Decision Tree algorithm, the tree sets rules for classifying data. Divides the inputs into homogeneous clusters according to differentials. It then divides the data until the leaves reach the maximum depth and repeat this process, selecting the one with the highest probability of accuracy.

## 4.5 Random Forest Algorithm
It is a classification algorithm derived from Random Forest decision trees. This algorithm works effectively even with large data sets. It can be used easily for Regression and Classification models. The algorithm starts with a tree structure, after the first entry is entered, other entries are entered down. It is divided into small clusters according to the relationships among the entries.

# 5. Conclusion
As a result of this study, we examined similar studies conducted in 2017, 2018, 2019 and 2020 for our Airbnb price determinant project. We grasped why, when and for what Airbnb, a Sharing economy business model, is used. We conclude that a price determinant system is required for these platform users. We have observed that regression and classification were the method with the most results in price determinant projects that were previously worked for Airbnb and projects in the field of sharing economy. We researched the algorithms which are used in classification and regression. According to the researches, We examined Logistic Regression, KNN, Naive Bayes, Random Forest and Decision Tree algorithms. This models and algorithms can use easily in a price determinant system. Because of that, We will use these algorithms and models in our project.

# 6. References
* [1] V. Raul Perez-Sanchez, Leticia Serrano-Estrada  , Pablo Marti, Raul-Tomas Mora-Garcia. The What, Where, and Why of Airbnb Price Determinants. December 2018.
* [2] Yuan Caı, Yongbo Zhou, Jıanyu (Jenny) Ma, Noel Scott. Price Determinants of Airbnb Listings: Evidence From Hong Kong. May 2019.
* [3] Insu Hong, Changsok Yoo. Analyzing Spatial Variance of Airbnb Pricing Determinants Using Multiscale GWR Approach. June 2020.
* [4] Yuanhang Luo (royluo), Xuanyu Zhou (xuanyu98), Yulian Zhou (zhouyl). Predicting Airbnb Listing Price Across Different Cities. December 14, 2019 
* [5] Kaggle. Airbnb İstanbul Dataset. 2018.





