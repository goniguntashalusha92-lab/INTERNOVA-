# Week 5 - Deep Learning & Neural Networks

6-Week AI Internship | Domain: Artificial Intelligence

**Name:** ____________________  **College:** Sri Venkateswara College of Engineering (SVCE), B.Tech CSM (CSE - AI & ML)

## Project structure
```
Week 5 - AI
|-- Project_Report.pdf                     Full report (Tasks 1-5)
|-- Task1_Deep_Learning_Fundamentals.pdf   Task 1 as a separate report
|-- Week5_NeuralNetwork_NumPy.ipynb        Tasks 2-5, executed (all outputs and graphs included)
|-- Week5_Keras_Colab.ipynb                The same tasks with TensorFlow/Keras (run in Google Colab)
|-- Datasets/                              iris.csv, digits.csv
|-- Screenshots/                           Code + output image of every cell of the NumPy notebook
`-- README.md
```

## Implementation notes
- `Week5_NeuralNetwork_NumPy.ipynb` builds the neural network **from scratch with NumPy** (Dense layers, ReLU and softmax, backpropagation, Adam optimizer). Its API mirrors Keras (`Sequential`, `Dense`, `summary`, `compile`, `fit`, `evaluate`). Backpropagation was verified against numerical gradients.
- `Week5_Keras_Colab.ipynb` contains the same experiments in TensorFlow/Keras. It is saved **without outputs**: open it in Google Colab, choose Runtime -> Run all, and add your own screenshots.

## Datasets
| Dataset | Used for | Source |
|---|---|---|
| Iris (150 rows) | Tasks 2-4 | R. A. Fisher (1936), UCI Machine Learning Repository |
| Handwritten Digits (1797 images, 8x8) | Task 5 mini project | UCI Optical Recognition of Handwritten Digits (Alpaydin & Kaynak), via scikit-learn |

## Results (test sets)
| Project | Network | Test accuracy |
|---|---|---|
| Iris flower classification (Tasks 2-4) | 4 -> 16 (ReLU) -> 8 (ReLU) -> 3 (softmax), 243 parameters, 100 epochs | 93.33% (28 of 30) |
| Handwritten digit recognition (Task 5) | 64 -> 64 (ReLU) -> 32 (ReLU) -> 10 (softmax), 6,570 parameters, 40 epochs | 96.39% (347 of 360) |

## How to run
```
pip install numpy pandas matplotlib scikit-learn notebook
jupyter notebook Week5_NeuralNetwork_NumPy.ipynb
```
For the Keras notebook: `pip install tensorflow`, or simply use Google Colab. Random seeds are fixed so the NumPy notebook gives the same results every run.
