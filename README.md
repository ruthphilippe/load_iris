# 🌸 Iris Classification with Neural Networks

This project uses a **neural network (TensorFlow/Keras)** to classify flowers in the classic [Iris dataset](https://archive.ics.uci.edu/ml/datasets/iris).  
The task is to predict whether a flower is **Setosa, Versicolor, or Virginica** based on 4 features:
- Sepal length
- Sepal width
- Petal length
- Petal width

---

## 📌 Project Overview
- Dataset: **Iris dataset** (150 samples, 3 classes, 4 features)  
- Framework: **TensorFlow / Keras**  
- Task: **Multi-class classification**  
- Metric: **Accuracy**  
- Achieved **Test Accuracy: 96.7%**

---

## ⚙️ Requirements
Install dependencies:
```bash
pip install tensorflow scikit-learn matplotlib seaborn
🧠 Model Architecture
Input layer: 4 features

Hidden layer 1: 16 units, ReLU

Hidden layer 2: 8 units, ReLU

Output layer: 3 units, Softmax

📊 Results
Test accuracy: 96.7%

Perfect classification of Setosa & Versicolor

Only 1 Virginica misclassified as Versicolor
