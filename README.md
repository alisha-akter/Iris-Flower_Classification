# Iris Flower Classification using Perceptron and ANN

## Project Overview
This project focuses on classifying Iris flowers into three different species using Machine Learning and Deep Learning techniques.

Two classification models are implemented and evaluated:
- **Perceptron:** A Machine Learning model using Scikit-learn.
- **Artificial Neural Network (ANN):** A Deep Learning model built using TensorFlow and Keras.

## Dataset
The Iris dataset contains information about three species of Iris flowers:
- Iris-setosa
- Iris-versicolor
- Iris-virginica

**Features:**
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

**Target:** Species

## Technologies & Libraries
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

## Project Workflow
1. Import necessary libraries.
2. Load and explore the Iris dataset.
3. Perform Exploratory Data Analysis (EDA) using Seaborn.
4. Separate features and target variables.
5. Encode categorical labels using LabelEncoder.
6. Split data into training and testing sets.
7. Standardize features using StandardScaler.
8. Train a Perceptron classification model.
9. Build and train an ANN model.
10. Evaluate model performance using accuracy and classification metrics.
11. Visualize training and validation accuracy.

## Models Used

### 1. Perceptron
A basic neural network-based classification algorithm implemented using Scikit-learn.

### 2. Artificial Neural Network (ANN)
A Sequential neural network consisting of:
- Input layer: 16 neurons, ReLU activation
- Hidden layer: 8 neurons, ReLU activation
- Output layer: 3 neurons, Softmax activation

**Model Configuration:**
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Epochs: 100
- Batch Size: 8

## Evaluation
The models are evaluated using:
- Accuracy Score
- Classification Report
- Training and Validation Accuracy Curves

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/alisha-akter/Iris-Flower_Classification.git
   ```

2. Install the required libraries:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
   ```

3. Make sure `Iris.csv` is available in the project directory.

4. Open the Jupyter Notebook or Google Colab and run the cells.

## Project Structure

```text
Iris-Flower-Classification/
│
├── Iris.csv
├── Iris.ipynb
└── README.md
```

## Learning Outcomes
- Understanding Machine Learning classification.
- Learning data preprocessing and feature scaling.
- Implementing a Perceptron model.
- Building an Artificial Neural Network using TensorFlow and Keras.
- Evaluating and visualizing model performance.

---

**Developed using Python, Scikit-learn, TensorFlow and Keras.**
