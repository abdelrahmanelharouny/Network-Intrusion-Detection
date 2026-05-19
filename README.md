# Network Intrusion Detection System (NIDS) using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-CIC--IDS2017-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)

## Project Overview
This project implements a Network Intrusion Detection System (NIDS) capable of identifying and classifying malicious network traffic. Utilizing the **CIC-IDS2017** dataset, the system leverages both traditional Machine Learning (ML) and Deep Learning (DL) techniques to distinguish between benign traffic and various types of cyberattacks, including DoS, DDoS, Brute Force, and Infiltration.

The project explores data preprocessing, feature engineering, and the implementation of multiple classification models to achieve robust detection capabilities.

## Dataset
- **Source**: CIC-IDS2017 (Canadian Institute for Cybersecurity)
- **Scale**: The processed dataset contains over 2.8 million records.
- **Features**: 79 network flow features (e.g., Flow Duration, Total Fwd Packets, Flow Bytes/s).
- **Classes**: Includes 'BENIGN' traffic and multiple attack classes (e.g., DoS Hulk, PortScan, DDoS).

## Project Structure
- `network-intrusion-detection-ids-ml-project.ipynb`: The main notebook covering:
  - Data loading and aggregation from multiple CSV files.
  - Comprehensive data cleaning and preprocessing.
  - Implementation and evaluation of **Logistic Regression** and **Naive Bayes** models.
- `FeedForward_Model.ipynb`: A deep learning focused notebook. **Note:** Despite the filename, this notebook implements a **Simple Recurrent Neural Network (SimpleRNN)** to capture sequential patterns in network traffic data.
  - Advanced data visualization (histograms, boxplots).
  - Feature engineering (e.g., calculating Average Packet Inter-Arrival Time).
  - Implementation of a Sequential model with SimpleRNN layers.

## Data Preprocessing
To ensure model performance, extensive preprocessing was performed:
1.  **Data Aggregation**: Concatenated multiple dataset files (Friday, Thursday, Wednesday, etc.) into a single DataFrame.
2.  **Cleaning**:
    - Handled missing values and infinite numbers.
    - Removed duplicate rows.
    - Corrected negative values in columns like 'Flow Duration'.
    - Dropped single-value constant columns and duplicate columns.
3.  **Scaling**: Applied `MinMaxScaler` to normalize numerical features to a [0, 1] range, crucial for neural network convergence.
4.  **Encoding**: Label encoding for the target variable (Attack Type).

## Models Implemented

### 1. Logistic Regression
A baseline linear model used for binary and multi-class classification. It provides a benchmark for performance and interpretability.
- **Metrics**: Evaluated using Confusion Matrix and Accuracy scores.

### 2. Naive Bayes
A probabilistic classifier based on Bayes' theorem, assuming independence between features. Effective for high-dimensional data.
- **Metrics**: Precision, Recall, F1-score (Classification Report).

### 3. K-Nearest Neighbors (KNN)
An instance-based learning algorithm that classifies data points based on the majority class of their k-nearest neighbors in the feature space.
- **Approach**: Non-parametric method suitable for multi-class classification.
- **Metrics**: Accuracy, Confusion Matrix, Classification Report.

### 4. Support Vector Machine (SVM)
A powerful supervised learning algorithm that finds the optimal hyperplane to separate different classes in high-dimensional space.
- **Kernel**: Utilizes kernel functions to handle non-linear decision boundaries.
- **Metrics**: Precision, Recall, F1-score, Accuracy.

### 5. Random Forest
An ensemble learning method that constructs multiple decision trees during training and outputs the mode of their predictions.
- **Advantages**: Reduces overfitting, handles high-dimensional data well, and provides feature importance rankings.
- **Metrics**: Accuracy, Confusion Matrix, Feature Importance scores.

### 6. Feed Forward Neural Network
A deep learning model with multiple fully connected layers designed to learn complex non-linear patterns in the network traffic data.
- **Architecture**:
  - Input layer matching the number of features
  - Multiple hidden layers with ReLU activation
  - Dropout layers for regularization
  - Output layer with `softmax` activation for multi-class classification
- **Training**: Optimized using `Adam` optimizer and `categorical_crossentropy` loss function.

## Key Results
- The models demonstrate the capability to detect high-volume attacks like DoS and DDoS with high accuracy.
- Data visualization revealed distinct distribution patterns for benign vs. malicious traffic in features like 'Flow Duration' and 'Packet Inter-Arrival Time'.
- The SimpleRNN model captures temporal dependencies in flow data, offering a more sophisticated approach compared to baseline models.

## Requirements
- Python 3.x
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn
- TensorFlow / Keras (for the RNN model)

## Usage
1.  Ensure the CIC-IDS2017 dataset files are located in the specified directory.
2.  Run `network-intrusion-detection-ids-ml-project.ipynb` for initial EDA and baseline ML models.
3.  Run `FeedForward_Model.ipynb` to train and evaluate the Deep Learning (RNN) model.
