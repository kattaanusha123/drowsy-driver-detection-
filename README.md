# Drowsy Driver Detection System

An AI-powered real-time drowsiness detection system developed using Deep Learning and Computer Vision techniques. The system continuously monitors the driver's eye state through webcam input and alerts the user when drowsiness is detected.

---

# Project Overview

Driver drowsiness is one of the major causes of road accidents. This project helps in preventing accidents by detecting whether the driver's eyes are open or closed in real time using a Convolutional Neural Network (CNN) model and Haar Cascade classifiers.

The system captures live video through a webcam, detects the face and eyes, classifies eye states, and triggers an alarm when drowsiness is detected continuously.

---

# Features

- Real-time webcam monitoring
- Eye state detection (Open / Closed)
- CNN-based classification model
- Haar Cascade face and eye detection
- Alert system using alarm sound
- Score-based drowsiness monitoring
- Continuous detection with live output

---

# Technologies Used

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Haar Cascade Classifier

---

# Project Workflow

1. Capture live video from webcam
2. Detect face and eyes using Haar Cascade
3. Preprocess eye images
4. Predict eye state using CNN model
5. Calculate drowsiness score
6. Trigger alarm if eyes remain closed continuously

---

# Folder Structure

```bash
drowsy-driver-detection/
│
├── dataset/
├── haarcascade/
├── model/
├── drowsy_detection.py
├── requirements.txt
├── README.md
└── alarm.wav
