# Traffic-Sign-Recognition
This project implements a Traffic Sign Recognition System using a Convolutional Neural Network (CNN) trained on traffic sign images. A Tkinter-based GUI allows users to upload an image of a traffic sign and instantly get the predicted sign label.

## Features
- Classifies 43 different traffic signs
- Uses a trained CNN model (Keras / TensorFlow)
- Simple and interactive GUI using Tkinter
- Supports real-time image upload and prediction
- Displays prediction confidence
- Uses PIL for image handling and NumPy for preprocessing

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- PIL (Pillow)
- Tkinter (GUI)
- CNN (Convolutional Neural Network)

## Model Details
- Input size: 30 × 30 RGB images
- Output: 43 traffic sign classes
- Architecture: CNN with convolutional, pooling, and dense layers
- Dataset: GTSRB (German Traffic Sign Recognition Benchmark)
