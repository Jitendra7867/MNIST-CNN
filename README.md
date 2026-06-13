# MNIST Model Comparison

This project explores how different neural network models perform on the MNIST handwritten digit dataset using the notebook [CNN.ipynb](CNN.ipynb).

## Project Goal
Compare three approaches:
- Perceptron (simple linear classifier)
- ANN (fully connected neural network)
- CNN (Convolutional Neural Network)

The notebook loads the MNIST dataset, preprocesses the images, trains each model, evaluates accuracy, and visualizes training performance and comparison results.

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- scikit-learn

## What the Notebook Includes
1. Loading and splitting the MNIST dataset
2. Normalizing pixel values
3. Building and training:
   - Perceptron
   - ANN
   - CNN
4. Comparing model accuracy
5. Plotting training curves and sample predictions

## How to Run
1. Open [CNN.ipynb](CNN.ipynb)
2. Run all cells in order
3. Review the generated plots and accuracy comparison

## Expected Outcome
You will see how a simple model compares with a deeper neural network and a CNN on the MNIST digit classification task.

## Notes
- The notebook uses TensorFlow/Keras for model creation and training.
- Accuracy and loss plots are generated to help compare model behavior visually.
