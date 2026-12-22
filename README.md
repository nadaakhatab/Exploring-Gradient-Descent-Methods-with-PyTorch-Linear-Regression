# Exploring Gradient Descent Methods Using PyTorch

## About the Project

In this project, I applied Linear Regression using PyTorch and compared three Gradient Descent methods to understand how each one learns and updates model parameters.

I used the **Diabetes dataset** from Scikit-learn, with BMI as the input feature and disease progression as the target.

## Methods Compared

- **Batch Gradient Descent:** Uses the entire dataset for each update.
- **Mini-Batch Gradient Descent:** Uses 32 samples per update.
- **Stochastic Gradient Descent (SGD):** Uses one sample per update.

All three methods use the same model, learning rate, and number of epochs. The main difference is the batch size.

## What’s Included

- Data preparation and standardization.
- Linear Regression model built with PyTorch.
- Training implementation for the three methods.
- Loss comparison after each update and per epoch.
- Visualization of the learned regression lines.
- Final comparison of model parameters, loss, updates, and training time.

## Tools Used

Python, PyTorch, Scikit-learn, and Matplotlib.

## Running the Notebook

Open `Notebook_Gradient_Descent_Comparison.ipynb` in Google Colab or Jupyter Notebook and run the cells in order.

## Final Note

The goal is to understand how changing the batch size affects the learning process, convergence, and computational time.
