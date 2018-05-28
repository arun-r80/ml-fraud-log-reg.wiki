# Welcome to the ml-fraud-log-reg wiki!

# ml-fraud-log-reg - MLCop

![MLCOP](https://github.com/arun-r80/ml-fraud-log-reg/blob/master/Screenshot.png)

A playground for detection of fradulent insurance claims, based on machine learning algorithms.

MLCop is a Logistic Regression based machine learning solution for fraud detection in medical insurance claims processing. MLCop provides user with a web-based form to enter medical claim details and prints the evaluation of entered claim as fradulent / non-fradulent, by consuming web services which expose a pre-trained Logistic Regression model.

***

## Solution Architecture

* Front end user interface : Web portal - Web application to enter claim details 
* Application Server : Run web services to provide evaluation of input data, based on pre-trained model 
* Backend machine learning components
     1.  Training data and configuration data for machine learning algorithms 
     2.  Trainer scripts for feature selection analysis and regression fitting. 
     3.  Persistence layer for feature selection and logarithmic regression model.
 
***
## Technical Architecture

 * **Front end:** Web form - HTML5/CSS3,JavaScript, AJAX, JSON
*  **Application Server:** Flask
*  **Backend :** 
1. _Python based machine learning kit_
1. _Algorithmic Library: Scikit; sklearn V 0.19.1_
1. _Data processing library: Pandas; pandas V 0.22.0_
1. _Application Server: Flask; flask V 0.12.2_
1. _Model Persistence Library: Scikit JobLib; sklearn.externals.joblib V 0.19.1_
1. _Utility libraries: jsonify_
1. _IDE:Anaconda_

