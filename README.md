# CIFAR-10 CNN Classification

This repository contains a **Convolutional Neural Network (CNN)** implementation for image classification using the **CIFAR-10 dataset**. The project is built with **TensorFlow** and **Keras**, and demonstrates the process of training, evaluating, and predicting images with a CNN model.

## Dataset
[CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html) is a collection of **60,000 32x32 color images** in **10 classes**, with **50,000 training images** and **10,000 test images**. Classes include:

- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

## Model Architecture
The CNN model consists of:

1. **Three Convolutional layers** with ReLU activation and max-pooling.
2. **Flatten layer** to convert 3D feature maps into 1D vector.
3. **Dense layers** for classification.
4. **Softmax output** for 10-class prediction.

The model is compiled with:

- **Optimizer:** Adam
- **Loss:** Sparse Categorical Crossentropy
- **Metrics:** Accuracy

## Installation
Clone the repository and install the required packages:

```bash
git clone https://github.com/yourusername/cifar10-tensorflow-cnn.git
cd cifar10-cnn-classification
pip install tensorflow matplotlib

