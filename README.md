\# 🚢 Titanic Survival Prediction using Machine Learning



\## 📌 Project Overview

This project predicts whether a passenger survived the Titanic disaster using Machine Learning techniques.  

The model is trained on the Titanic dataset and evaluated using multiple performance metrics such as accuracy, precision, recall, and confusion matrix.



This project demonstrates a complete Machine Learning pipeline including data preprocessing, model training, evaluation, and model saving.



---



\## 🎯 Objectives

The main objectives of this project are:



\- To analyze the Titanic dataset

\- To preprocess and clean the data

\- To convert categorical variables into numerical form

\- To train a Machine Learning model

\- To evaluate model performance

\- To save the trained model

\- To create a professional GitHub project



---



\## 📊 Dataset Description

The dataset used in this project is the Titanic dataset.



\### Features:

\- Pclass: Passenger class (1st, 2nd, 3rd)

\- Sex: Gender of passenger

\- Age: Age of passenger

\- SibSp: Number of siblings/spouses aboard

\- Parch: Number of parents/children aboard

\- Fare: Ticket fare

\- Embarked: Port of embarkation (C, Q, S)



\### Target Variable:

\- Survived:  

&nbsp; - 0 = Did not survive  

&nbsp; - 1 = Survived  



---



\## ⚙️ Data Preprocessing

The following preprocessing steps were performed:



\- Handling missing values in Age and Embarked columns

\- Dropping unnecessary columns (Cabin, Name, Ticket, PassengerId)

\- Encoding categorical variables (Sex, Embarked)

\- Feature selection for model training



---



\## 🧠 Machine Learning Model

Algorithm used in this project:



\- Random Forest Classifier



Steps followed:

\- Split data into training and testing sets (80% train, 20% test)

\- Train the model using training data

\- Predict results using test data



---



\## 📈 Model Evaluation

The model was evaluated using the following metrics:



\- Accuracy Score

\- Precision

\- Recall

\- F1-score

\- Confusion Matrix

\- Feature Importance Visualization



\### ✅ Model Accuracy:

Accuracy ≈ 0.81 (81%)





This shows that the model performs well in predicting passenger survival.



---



\## 📊 Visualization

The following visualizations were created:



\- Confusion Matrix Heatmap

\- Feature Importance Bar Chart



These visualizations help in understanding model performance and important features.



---



\## 💾 Model Saving

The trained model was saved as:

titanic\_model.pkl





This file can be reused for future predictions without retraining the model.



---



\## ▶ How to Run the Project



Follow these steps to run the project:



1\. Clone this repository to your system:

```bash

git clone https://github.com/jawwadhameed-lab/titanic-ml-project.git



2.Install the required Python libraries:

pip install pandas numpy matplotlib seaborn scikit-learn joblib



3.Open Jupyter Notebook and run the project file:

titanic\_project.ipynb



After running the notebook, you will see model training, evaluation results, and visualizations.



---



\##Project Structure

titanic-ml-project/

│

├── titanic.csv

├── titanic\_project.ipynb

├── titanic\_model.pkl

├── README.md

└── requirements.txt



\##🛠️ Technologies Used



* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook
* Joblib





\##👨‍💻 Author



Jawwad Hameed

Machine Learning Student





\##⭐ Conclusion



This project demonstrates how Machine Learning can be applied to real-world datasets to solve classification problems.

The Random Forest model achieved good accuracy and the project follows a complete Machine Learning workflow.



This project can be further improved by using advanced algorithms and hyperparameter tuning.





