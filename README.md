<!-- Project Title -->
Mobile Phone Pricing Prediction Using Machine Learning

<!-- Objective -->
a machine learning model that predicts the price category(0:low cost to 3:very high cost) of a mobile phone based on the specifications such as RAM, battery power,screen resolution etc.


<!-- Dataset Description-->
Total Records-2000 rows
Total Features- 21 columns (20 features+ 1 target)
Target column-price_range(value-0,1,2,3)

-no missing values
-all columns are numeric

<!-- Steps i followed -->

1. firstly i imported libraries which is required (pandas,numpy,seaborn etc.)
2. loaded the dataset by use of pd.read_csv()
3. checked the data info and shape.
4. checked if any missing value present by use of .isnull().sum()-there were no missing values.
5. performed EDA(Exploratory Data Analysis)
-checked correlation matrix using seaborn heatmap
-plotted boxplot 
-check that RAM has strong relation with price range

6. after that i split the daysey into(80/20)

7. than i use standard scaler to normalize the values because some features has large values and some has very small.

8. i used logictic regressionn for model building

9. evaluated the models with accuracy,confusion matrix and classification report

<!-- what i learned -->
1. i learn about standard scaler to normalize the values
2. how to perform EDA in model
3. newly evaluates the classification report.


<!-- Results -->
Accuracy: 0.9775
              precision    recall  f1-score   support

           0       1.00      0.97      0.99       105
           1       0.95      1.00      0.97        91
           2       0.99      0.95      0.97        92
           3       0.97      0.99      0.98       112

    accuracy                           0.98       400
   macro avg       0.98      0.98      0.98       400
weighted avg       0.98      0.98      0.98       400

[[102   3   0   0]
 [  0  91   0   0]
 [  0   2  87   3]
 [  0   0   1 111]]

 <!-- Author -->

 "Apurva Guleria"
ML intern at Unified Mentor