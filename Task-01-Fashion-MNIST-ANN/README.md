# Fashion MNIST Image Classification using ANN

This project implements a simple Artificial Neural Network (ANN) to classify images from the Fashion MNIST dataset. The notebook trains the model, evaluates its performance, and visualizes the predictions.

---

## Outputs

### Dataset Visualization

The notebook displays sample images from the Fashion MNIST dataset along with their corresponding class labels before training.

---

### Training Progress

During training, the model shows the training and validation accuracy for each epoch. An accuracy curve is plotted to monitor the learning process and detect possible overfitting.

---

### Model Performance

After training, the model is evaluated on the test dataset.

The evaluation outputs include:

* Test Loss
* Test Accuracy (typically around **88%–90%**)

---

### Confusion Matrix

A confusion matrix is generated to visualize how well the model classifies each clothing category.

It highlights:

* Correct classifications along the diagonal.
* Misclassifications between visually similar classes such as **Shirt**, **T-shirt/Top**, **Pullover**, and **Coat**.

---

### Classification Report

The notebook prints a classification report containing:

* Precision
* Recall
* F1-Score
* Support

for each of the ten Fashion MNIST classes.

---

### Prediction Visualization

Several test images are displayed with:

* **Predicted Label**
* **True Label**

Correct predictions are highlighted in **green**, while incorrect predictions are highlighted in **red**, making it easy to inspect the model's performance visually.

---

## Summary

The Artificial Neural Network successfully learns to classify Fashion MNIST images with good accuracy. While it performs very well on visually distinct classes such as **Trouser**, **Sneaker**, **Bag**, and **Ankle Boot**, it occasionally confuses similar clothing items like **Shirt**, **Pullover**, and **Coat**. Overall, the project demonstrates the effectiveness of a basic ANN for image classification and provides a solid baseline for future improvements using Convolutional Neural Networks (CNNs).
