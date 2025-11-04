# *Hybrid MDLSTM-Transformer Model for Rainfall Forecasting*

This project implements a *Hybrid MDLSTM-Transformer Model* for *Rainfall Forecasting* using *Bayesian Optimization* for hyperparameter tuning. The model is designed to capture *both local spatiotemporal dependencies* (via MDLSTM) and *global temporal dependencies* (via Transformer) in rainfall prediction, with the objective of improving accuracy, efficiency, and scalability.

## *Project Overview*

The project aims to develop a model capable of forecasting rainfall in the *Swat River Basin* using meteorological data. The hybrid model integrates:
- *Multi-Dimensional LSTM (MDLSTM)* to capture *spatiotemporal dependencies* in meteorological data (e.g., precipitation, temperature, humidity, etc.).
- *Transformer* to model *long-range temporal dependencies*.
- *Bayesian Optimization* for *automatic hyperparameter tuning* to improve model performance and reduce training time.

The model is trained using historical meteorological data from *NASA LaRC (2001-2024)*.

## *Installation*

### *Prerequisites*
Ensure you have the following installed:
- Python 3.7 or higher
- PyTorch (for deep learning models)
- NumPy (for numerical computations)
- Pandas (for data manipulation)
- Scikit-learn (for model evaluation)
- Matplotlib/Seaborn (for visualization)

To install the required packages, you can use pip:
bash
pip install torch numpy pandas scikit-learn matplotlib seaborn

---

## *Usage*

### *1. Load Data:*

The dataset should be placed in the data/ folder as swat_rainfall_data.csv. This dataset should contain columns such as Precipitation, Temperature_Max, Temperature_Min, Humidity, and Wind_Speed.

### *2. Preprocess Data:*

The data preprocessing steps are handled in the utils/data_preprocessing.py file. It includes handling missing values and splitting the data into training, validation, and test sets.

### *3. Train the Model:*

To train the model, run the main.py file. This file:
- Loads and preprocesses the data.
- Initializes the *Hybrid MDLSTM-Transformer model*.
- Uses *Bayesian Optimization* for hyperparameter tuning.
- Trains the model using *Mean Squared Error (MSE)* loss function for regression tasks.

Run the following command:

bash
python main.py
### *4. Evaluate the Model:*

After training, the model will be evaluated using metrics such as:
- *MAE* (Mean Absolute Error)
- *MSE* (Mean Squared Error)
- *RMSE* (Root Mean Squared Error)
- *R²* (Coefficient of Determination)
- *Precision, **Recall, **F1 Score, **Accuracy* (for event classification)

The results will be saved in the results/ folder as evaluation_results.csv.

---

## *Model Explanation*

### *1. MDLSTM (Multi-Dimensional LSTM)*

The *MDLSTM* model is designed to capture *both temporal and spatial dependencies*. It extends the traditional LSTM by adding multiple dimensions (such as longitude, latitude, and time) to better model spatiotemporal data like rainfall. It is equipped with a custom LSTM cell to compute the necessary gating mechanisms (input, forget, output) across spatial dimensions.

### *2. Transformer Model*

The *Transformer* architecture is used to model *long-range temporal dependencies*. It relies on the self-attention mechanism to capture global relationships between various features over time. This is critical for understanding how environmental variables interact over long periods and can be crucial for rainfall forecasting in regions with complex climate patterns.
### *3. Bayesian Optimization*

*Bayesian Optimization* is used to automatically tune the hyperparameters of both the MDLSTM and Transformer models. It optimizes hyperparameters such as:
- *Learning rate*
- *Hidden layer size*
- *Dropout rate*
- *Number of layers*

This process improves the performance of the model by efficiently searching for the best hyperparameter configurations.

---

## *Results*

The model is evaluated using various metrics like *MAE, **MSE, **RMSE, **R², and classification metrics (for detecting rainfall events). Preliminary results show that the **Hybrid MDLSTM-Transformer* model outperforms traditional models like CNN, SVM, XGBoost, and standard LSTM/Transformer models.

### *Sample Output:*

bash
Epoch [10/100], Loss: 0.0275
Epoch [20/100], Loss: 0.0221
...
Test Loss: 0.0194


### *Metrics:*

| Model                     | MAE   | MSE   | RMSE  | R²    | Precision | Accuracy | Recall | F1 Score |
|---------------------------|-------|-------|-------|-------|-----------|----------|--------|----------|
| Hybrid BOMDLSTM-Transformer | 0.0074| 0.080 | 0.283 | 0.930 | 0.92      | 0.95     | 0.93   | 0.92     |

---
