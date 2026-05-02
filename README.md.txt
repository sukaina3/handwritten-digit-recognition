Handwritten Digit Recognition using CNN

This project implements a deep learning model to recognize handwritten digits (0–9) using the MNIST dataset. It also includes a GUI where users can draw digits and get real-time predictions.

Dataset
MNIST dataset of handwritten digits (28x28 grayscale images)

Model Architecture
Convolutional Neural Network (CNN)
Layers used:
Conv2D + ReLU
MaxPooling
Flatten
Dense layers
Dropout (to prevent overfitting)

Features
Train a CNN model on MNIST dataset
Achieve high accuracy on test data
Save trained model (mnist.h5)
GUI application to draw digits and predict them in real-time
Displays prediction with confidence score

Technologies Used
Python
TensorFlow / Keras
NumPy
Tkinter (GUI)
PIL (Image processing)

Workflow
Load and preprocess dataset
Train CNN model
Evaluate model accuracy
Save trained model
Use GUI to draw and predict digits

Results
Achieved high accuracy (~98% depending on training)
Real-time digit recognition via GUI

Project Structure
Training script → model creation
GUI script → digit drawing and prediction
Model file → mnist.h5

Objective
To understand image classification using CNN and build an interactive application for real-time predictions.

Future Improvements
Improve UI design
Deploy as web application
Use advanced architectures (CNN variants)

Author
Sukaina Maryam