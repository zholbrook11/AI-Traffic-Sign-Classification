# AI-Traffic-Sign-Classification
AI classification pipeline to recognize various traffic signs and signals.

# Overview

This project explores the use of artificial intelligence and computer vision for traffic sign recognition, a key perception task in Advanced Driver Assistance Systems (ADAS) and autonomous driving.

Using the German Traffic Sign Recognition Benchmark (GTSRB), the project will develop and compare machine-learning models that classify traffic signs from images. It will also evaluate model robustness under simulated real-world conditions, including blur, low lighting, rotation, and partial occlusion.

# Objectives

Develop a traffic sign classification pipeline using Python and PyTorch.

Compare traditional machine learning, convolutional neural networks (CNNs), and transfer learning.

Evaluate model performance using accuracy, precision, recall, and F1-score.

Investigate how image degradation affects classification accuracy.

Analyze model errors and robustness across different traffic sign classes.

# Dataset

German Traffic Sign Recognition Benchmark (GTSRB)

GTSRB contains images of traffic signs across 43 classes, including speed limits, warning signs, and mandatory instructions.

Dataset: GTSRB Official Website

# Methodology

The project will compare three approaches:

Traditional Machine Learning: Establish a baseline using image features and a classifier such as an SVM.

Convolutional Neural Network: Train a CNN to learn visual features directly from images.

Transfer Learning: Evaluate a pretrained image-classification model on the dataset.

Models will be evaluated on clean images and under simulated conditions such as motion blur, reduced brightness, rotation, partial occlusion, and reduced resolution.

Performance will be compared using classification metrics, confusion matrices, and accuracy degradation under different conditions.

# Technology Stack

Python

PyTorch and torchvision

scikit-learn

NumPy and pandas

Matplotlib

Google Colab

# Limitations

This project is intended for educational and research purposes. It is nowhere near fit for deployment in real vehicles or safety critical driving applications.

# Academic Context

Course project for CSI-4130/5130: Artificial Intelligence
