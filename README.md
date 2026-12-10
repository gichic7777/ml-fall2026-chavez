# ml-fall2026-chavez
#Using machine learning for predicting home sales prices #University of Oklahoma 

#This repository hosts code used to complete requirements for my Fundamentals of Machine Learning Course.
Library Versions used to run the code were:
scikit-learn version: 1.6.1
PyTorch version: 2.14.1+cpu

#There are no datasets stored here. Instead, the call for the datasets is built into the notebook to import directly from the Kaggle website and the Federal Reserve.
#Two datasets were used:  Ames, Iowa Housing Dataset created by Dean De Cook, and the Federal Reserve Mortgage Interest Rates.
#Each section must be run in sequence, from top to bottom.
#The entire housing dataset (all variables and all rows) was used for the machine learning modeling, cleaned and tuned.
#Models evaluated were Ridge Regression as the baseline and compared to two Ensemble Algorithms:  Random Forest and Gradient Boosting.

#The Research Questions were:  
1) Are Machine Learning Tools effective in predicting actual home sales prices? Yes, they are very effective, but there is still much room for improvement. All three were able to predict home sales prices, with gradient boosting having the best overall scores.
   
3) Does the effectiveness of the tool vary by the current mortgage rates? The models showed no effect due to the FRED 30 yr. mortgage rates.

