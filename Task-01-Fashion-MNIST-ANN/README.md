# Fashion MNIST Image Classification using Artificial Neural Network (ANN)

A deep learning project that builds a simple Artificial Neural Network (ANN) to classify clothing images from the Fashion MNIST dataset using TensorFlow/Keras. The project demonstrates the complete machine learning workflow, including data preprocessing, model training, evaluation, and prediction visualization.

---

## Features

* Load the Fashion MNIST dataset
* Perform data preprocessing and normalization
* Build an ANN using TensorFlow/Keras
* Train and validate the model
* Evaluate model performance using test accuracy
* Generate a confusion matrix
* Display a classification report
* Visualize sample predictions

---

## Dataset

The project uses the **Fashion MNIST** dataset, which contains grayscale images of clothing items.

* **Training Images:** 60,000
* **Testing Images:** 10,000
* **Image Size:** 28 × 28 pixels
* **Classes:** 10

| Label | Class       |
| ----- | ----------- |
| 0     | T-shirt/Top |
| 1     | Trouser     |
| 2     | Pullover    |
| 3     | Dress       |
| 4     | Coat        |
| 5     | Sandal      |
| 6     | Shirt       |
| 7     | Sneaker     |
| 8     | Bag         |
| 9     | Ankle Boot  |

---

## Project Structure

```text
Fashion-MNIST-ANN/
│
├── Fashion_MNIST_ANN.ipynb
├── README.md
└── requirements.txt
```

---

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib
* Scikit-learn

---

## Model Architecture

The Artificial Neural Network consists of:

```text
Input Layer (28×28 Images)
        │
     Flatten
        │
 Dense (128, ReLU)
        │
 Dense (64, ReLU)
        │
Dense (10, Softmax)
```

---

## Data Preprocessing

The following preprocessing steps are applied before training:

* Normalize pixel values to the range **[0, 1]**
* Convert class labels using One-Hot Encoding
* Display sample images for visualization

---

## Training Configuration

| Parameter        | Value                    |
| ---------------- | ------------------------ |
| Optimizer        | Adam                     |
| Loss Function    | Categorical Crossentropy |
| Metric           | Accuracy                 |
| Epochs           | 10                       |
| Batch Size       | 64                       |
| Validation Split | 20%                      |

---

## Evaluation Metrics

The model is evaluated using:

* Test Accuracy
* Test Loss
* Confusion Matrix
* Classification Report

---

## Results

The model achieves approximately **88%–90% test accuracy** on the Fashion MNIST test dataset.

### Strengths

* High accuracy on classes with distinct visual features such as:

  * Trouser
  * Sneaker
  * Sandal
  * Bag
  * Ankle Boot

### Challenges

Some confusion occurs between visually similar clothing categories, including:

* Shirt
* T-shirt/Top
* Pullover
* Coat

---

## Sample Outputs

The notebook includes:

* Training and validation accuracy curves
* Confusion matrix
* Classification report
* Sample predictions with true and predicted labels

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Fashion-MNIST-ANN.git
```

Move to the project directory:

```bash
cd Fashion-MNIST-ANN
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Open the Jupyter Notebook and run all cells:

```bash
jupyter notebook Fashion_MNIST_ANN.ipynb
```

or

```bash
jupyter lab
```

---

## Requirements

```text
tensorflow
numpy
matplotlib
scikit-learn
```

You can install them using:

```bash
pip install tensorflow numpy matplotlib scikit-learn
```

---

## Future Improvements

* Replace the ANN with a Convolutional Neural Network (CNN)
* Apply data augmentation
* Perform hyperparameter tuning
* Add model saving and loading functionality
* Deploy the trained model as a web application

---

## License

This project is intended for educational purposes.
