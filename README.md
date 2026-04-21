\# Self-Pruning Neural Network



\## 📌 Overview

This project implements a self-pruning neural network using PyTorch. The model learns to remove unnecessary weights during training using learnable gate parameters.



\## ⚙️ Features

\- Custom Prunable Linear Layer

\- L1 Regularization for Sparsity

\- Automatic Weight Pruning

\- CIFAR-10 Dataset



\## 📊 Results

\- Accuracy: 42.39%

\- Sparsity: 91.10%



\## 🧠 Key Concept

The model uses sigmoid-based gates and L1 regularization to enforce sparsity, allowing it to dynamically prune less important weights during training.



\## 🚀 Tech Stack

\- Python

\- PyTorch

\- Google Colab



\## 📉 Conclusion

The model successfully reduces parameters while maintaining reasonable accuracy, making it suitable for efficient deployment.



