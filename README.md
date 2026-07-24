# House-Price-Prediction
This project applies machine learning techniques to predict house prices based on various features such as location, size, number of rooms, and other property attributes. The goal is to build a reliable regression model that can assist buyers, sellers, and real estate professionals in estimating property values.
## Dataset
- Source:Kaggle House Prices dataset
- Features: Square footage, number of bedrooms/bathrooms, location, year built, etc.
- Preprocessing: Handling missing values, encoding categorical variables, feature scaling

## Model Approach
Explored multiple regression models: Linear Regression, Random Forest, Gradient Boosting
Selected the best performing model based on RMSE and R² scores
Conducted feature importance analysis to identify key drivers of house prices

## Training
- Framework: Scikit-learn / XGBoost
- Evaluation metrics: RMSE, MAE, R²
- Hyperparameter tuning with GridSearchCV

## Results
- Achieved good accuracy of 81%
- Model successfully predicts house prices with strong correlation to actual values
- Feature importance shows location and square footage as top predictors
