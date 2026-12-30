# Kaggle ML & Deep Learning Benchmarks

Two supervised learning and computer vision benchmark notebooks in Python using **TensorFlow/Keras** and **scikit-learn**, evaluated on Kaggle public leaderboards. Raw Kaggle CSVs are omitted; download directly from the competition pages to re-run.

## 1. Digit Recognizer — CNN ([`digit-recognizer-cnn/`](digit-recognizer-cnn/))

- **Task:** 10-class image classification on 28×28 grayscale handwritten digits (Kaggle *Digit Recognizer*).
- **Model:** Convolutional Neural Network (`Conv2D`, `BatchNormalization`, `MaxPooling2D`, `Dropout`, `Dense`) in TensorFlow/Keras.
- **Public Leaderboard Score:** **0.99257**
- **Notebook:** [`digit-recognizer-cnn/mnist_digit_recognizer_cnn.ipynb`](digit-recognizer-cnn/mnist_digit_recognizer_cnn.ipynb)

## 2. Titanic Classification Comparison ([`titanic-classification/`](titanic-classification/))

- **Task:** Binary tabular classification comparing three supervised models (`pandas`, `NumPy`, `scikit-learn`).

| Classifier | Kaggle Public Score |
|---|---:|
| **Random Forest** | **0.77511** |
| Decision Tree | 0.76794 |
| Gaussian Naive Bayes | 0.74641 |

- **Notebook:** [`titanic-classification/titanic_survival_classification.ipynb`](titanic-classification/titanic_survival_classification.ipynb)
