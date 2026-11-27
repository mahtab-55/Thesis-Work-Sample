
# Model Performance and Evaluation

This folder presents the performance evaluation of the developed Artificial Neural Network (ANN) models for daylight prediction.

The evaluation includes two models: the Even-Floor Model and the Odd-Floor Model. Their predictive performance is assessed using R², MAE, and MSE, alongside visual comparisons of predicted and actual values and training and validation loss curves.

## 1. Even-Floor ANN Model

The Even-Floor Model was trained using data from the even-numbered floors.

### 1.1 Training and Validation Loss

The following figure illustrates the training and validation loss throughout the model training process.

(Daylight_ANN/Even_Floor_Model/Training_Validation_Loss.png)
](https://github.com/mahtab-55/Thesis-Work-Sample/blob/main/05_Results/Even_Floor_Model/Predicted_vs_Actual.png)
### 1.2 Predicted vs. Actual

The following figure compares the model predictions with the actual simulation results for the daylight output metrics.

![Even-Floor Predicted vs Actual](Daylight_ANN/Even_Floor_Model/Predicted_vs_Actual.png)

### 1.3 Performance Metrics

Model	Metrics	R2
ANN	MAE
ANN	RMSE
ANN
Daylight	Overall	0.994	1.110	2.347
	DA	0.995	-	-
	GA	0.996	-	-
	UDI	0.987	-	-
	ASE	0.999	-	-
View quality	VQI	0.914	0.034	0.070

## 2. Odd-Floor ANN Model

The Odd-Floor Model was developed to predict daylight performance on the odd-numbered floors.


### 2.1 Predicted vs. Actual

The following figure compares the model predictions with the actual simulation results for the daylight output metrics.

![Odd-Floor Predicted vs Actual](Daylight_ANN/Odd_Floor_Model/Predicted_vs_Actual.png)

### 2.3 Performance Metrics

Model	Metrics	R2
ANN	MAE
ANN	RMSE
ANN
Daylight	Overall	0.948	2.225	4.543
	DA	0.967	-	-
	GA	0.966	-	-
	UDI	0.857	-	-
	ASE	0.998	-	-
View quality	VQI	0.845	0.061	0.089
