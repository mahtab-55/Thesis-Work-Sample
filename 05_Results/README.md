
# Model Performance and Evaluation

This folder presents the performance evaluation of the developed Artificial Neural Network (ANN) models for daylight prediction.

The evaluation includes two models: the Even-Floor Model and the Odd-Floor Model. Their predictive performance is assessed using R², MAE, and MSE, alongside visual comparisons of predicted and actual values and training and validation loss curves.

## 1. Even-Floor ANN Model

The Even-Floor Model was trained using data from the even-numbered floors.

### 1.1 Training and Validation Loss

The following figure illustrates the training and validation loss throughout the model training process.

![Even-Floor Predicted vs Actual](Even_Floor_Model/Training_Validation_Loss.png)

### 1.2 Predicted vs. Actual

The following figure compares the model predictions with the actual simulation results for the daylight output metrics.

![Even-Floor Predicted vs Actual](Even_Floor_Model/Predicted_vs_Actual.png)

### 1.3 Performance Metrics


### Performance Metrics – Even-Floor ANN Model

| Model | Metrics | R² | MAE | RMSE |
|---|---|---:|---:|---:|
| Daylight ANN | Overall | 0.994 | 1.110 | 2.347 |
| Daylight ANN | DA | 0.995 | – | – |
| Daylight ANN | GA | 0.996 | – | – |
| Daylight ANN | UDI | 0.987 | – | – |
| Daylight ANN | ASE | 0.999 | – | – |
| View Quality ANN | VQI | 0.914 | 0.034 | 0.070 |


## 2. Odd-Floor ANN Model

The Odd-Floor Model was developed to predict daylight performance on the odd-numbered floors.


### 2.1 Predicted vs. Actual

The following figure compares the model predictions with the actual simulation results for the daylight output metrics.

![Odd-Floor Predicted vs Actual](Odd_Floor_Model/Predicted_vs_Actual.png)

### 2.3 Performance Metrics


### Performance Metrics – Odd-Floor ANN Model

| Model | Metrics | R² | MAE | RMSE |
|---|---|---:|---:|---:|
| Daylight ANN | Overall | 0.948 | 2.225 | 4.543 |
| Daylight ANN | DA | 0.967 | – | – |
| Daylight ANN | GA | 0.966 | – | – |
| Daylight ANN | UDI | 0.857 | – | – |
| Daylight ANN | ASE | 0.998 | – | – |
| View Quality ANN | VQI | 0.845 | 0.061 | 0.089 |

