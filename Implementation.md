# Implementation Logic
  MLCop has following architectural components  to provide a machine learning solution for fraud detection:
* Web application - to provide user interface for Insurance provider companies
* Application server - which exposes trained machine learning models as a web service
* Machine Learning layer - which contains codebase to pre-process training data, select features from training data and regression model for prediction. 
MLCop has a persistence mechanism to cache feature selection model and training model, to provide minimal lead time  for API logs.

***

# Code walkthrough 
## Web application
[index.html](https://github.com/arun-r80/ml-fraud-log-reg/blob/master/index.html) - HTML page with form fields to enter claims data. Provides prediction on claim details on submission of claim request.
## Application Server
[urls.py](https://github.com/arun-r80/ml-fraud-log-reg/blob/master/source/ml/urls.py) - Contains code to bootstrap Flask application server. Handles request from clients to validate claims data as a RESTful service. 
## Machine learning
Contains following modules for pre-processing to prediction of fraudulent data:

[loadtrainingdata.py](https://github.com/arun-r80/ml-fraud-log-reg/blob/master/source/ml/loadtrainingdata.py) - Reads training data from csv file, provides looks on claim data, and prepares CLAIMREJECTNO field, which is used for classifying training data as fradulent / non-fraudulent. 

[trainmodel.py](https://github.com/arun-r80/ml-fraud-log-reg/blob/master/source/ml/trainmodel.py) - Use Recursive Feature Elimination algorithm to select significant independent variables from feature set. Save feature selection model as file dump.

[classifier.py](https://github.com/arun-r80/ml-fraud-log-reg/blob/master/source/ml/classifier.py) - Use Logistic Regression algorithm to fit training data on claim status. Save regression model as file dump.

[predictor.py](https://github.com/arun-r80/ml-fraud-log-reg/blob/master/source/ml/predictor.py) - Uni-function python module to provide prediction on input data set

## Testing

Run following automated test case for a positive and negative prediction of input data:

[test.py](https://github.com/arun-r80/ml-fraud-log-reg/blob/master/source/ml/test/test.py) - Provides a positive and negative case execution, and provides prediction result for union of feature set of selected variables.





