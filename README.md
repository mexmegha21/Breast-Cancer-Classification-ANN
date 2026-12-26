# 🧠 Breast Cancer Classification Using Artificial Neural Network (ANN)

A Machine Learning project that uses an **Artificial Neural Network (ANN)** to classify breast tumours as **Malignant or Benign** using the Breast Cancer Wisconsin Diagnostic Dataset.

The model is developed using Python, TensorFlow, and Keras, with data preprocessing, model training, evaluation, and performance visualization.

## 🎯 Project Objective

To develop an ANN-based binary classification model that analyzes tumour-related features and predicts whether a tumour is malignant or benign.

## 📊 Dataset

- **Dataset:** Breast Cancer Wisconsin Diagnostic Dataset
- **Source:** Scikit-learn
- **Total Records:** 569
- **Input Features:** 30
- **Target Classes:**
  - `0` – Malignant
  - `1` – Benign

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

1. Load the Breast Cancer dataset.
2. Explore the dataset and analyze features.
3. Separate input features and target labels.
4. Split the dataset into 80% training and 20% testing.
5. Apply feature scaling using StandardScaler.
6. Build the Artificial Neural Network.
7. Compile and train the model.
8. Evaluate model performance.
9. Generate predictions and confusion matrix.
10. Visualize training and validation accuracy.

## 🧠 ANN Architecture

| Layer | Neurons | Activation |
|---|---:|---|
| Input Layer | 30 | — |
| Hidden Layer 1 | 16 | ReLU |
| Hidden Layer 2 | 8 | ReLU |
| Output Layer | 1 | Sigmoid |

**Model Configuration:**
- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Epochs: 30
- Batch Size: 16
- Validation Split: 20%

## 📈 Model Performance

| Evaluation Metric | Result |
|---|---:|
| Training Accuracy | 99.18% |
| Testing Accuracy | 95.61% |

### Confusion Matrix

| Actual / Predicted | Malignant | Benign |
|---|---:|---:|
| Malignant | 41 | 1 |
| Benign | 4 | 68 |

The model correctly classified 109 out of 114 test samples.

### Performance Visualization

The project includes:
- Confusion Matrix
- Training vs Validation Accuracy Graph
- Classification Report

## 📂 Project Structure

```text
Breast-Cancer-Classification-ANN/
│
├── ANN_breast_cancer.ipynb
├── breast_cancer_ann.keras
├── Confusion_Matrix.png
├── Training_Accuracy_Graph.png
├── Breast_Cancer_ANN_Project_Report.pdf
└── README.md
```

## 🚀 How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/mexmegha21/Breast-Cancer-Classification-ANN.git
```

**2. Navigate to the project directory**

```bash
cd Breast-Cancer-Classification-ANN
```

**3. Install the required libraries**

```bash
pip install tensorflow numpy pandas matplotlib scikit-learn jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open and run `ANN_breast_cancer.ipynb`.**

## 🎓 Key Learnings

- Understanding Artificial Neural Networks.
- Data preprocessing and feature scaling.
- Building neural network architectures using TensorFlow and Keras.
- Binary classification using the Sigmoid activation function.
- Model evaluation using accuracy, precision, recall, F1-score, and confusion matrix.
- Visualizing model training performance.

## ⚠️ Disclaimer

This project is developed for educational purposes only. It is not intended for clinical diagnosis or medical decision-making.

## 👩‍💻 Author

**Megha C**

B.Tech – Artificial Intelligence and Data Science

GitHub: [@mexmegha21](https://github.com/mexmegha21)

---

⭐ If you find this project interesting, consider giving it a star!
