# Cat vs Dog CNN

A Convolutional Neural Network (CNN) built from scratch using TensorFlow/Keras to classify images as either **Cat** or **Dog**.

## Project Overview

This project demonstrates the complete workflow of building an image classification model:

- Dataset preparation
- Image cleaning and preprocessing
- Image resizing and normalization
- CNN architecture design
- Model training
- Validation
- Performance visualization
- Real-image prediction

## Dataset

The model was trained using the Microsoft Cats vs Dogs dataset.

The dataset contains approximately 25,000 images of cats and dogs.

The dataset itself is not included in this repository.

## Model Architecture

The CNN contains:

- Conv2D: 32 filters
- MaxPooling2D
- Conv2D: 64 filters
- MaxPooling2D
- Conv2D: 128 filters
- MaxPooling2D
- Flatten
- Dense: 128 neurons
- Dropout
- Dense: 1 neuron with binary classification

Total parameters:

**3,304,769**

## Training

Images were resized to:

`128 × 128 × 3`

The images were normalized to the range:

`0 - 1`

The model was trained using binary classification.

## Results

Final validation accuracy:

**83.41%**

Final validation loss:

**0.3869**

Training accuracy reached approximately:

**86.08%**

## Technologies

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Pillow

## Notebook

The complete implementation is available here:

`cnn-from-scratch-mnist.ipynb`

## What I Learned

Through this project I learned:

- How CNNs process images
- Convolution and feature extraction
- Pooling
- Flattening feature maps
- Binary classification
- Loss functions
- Model training
- Validation
- Overfitting
- Image preprocessing
- Model evaluation

## Future Improvements

- Data augmentation
- Batch normalization
- Early stopping
- Learning-rate scheduling
- Transfer learning
- Improve validation accuracy
- Deploy the model as a web application

---

Built with TensorFlow/Keras.
