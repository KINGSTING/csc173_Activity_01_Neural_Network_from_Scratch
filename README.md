# CSC173 Activity 01 - Neural Network from Scratch 🧠

**Date:** October 22, 2025  
**Team:** Caine Ivan Bautista, Jemar John Lumingkit

## Project Overview 🎯

This project implements a simple, two-layer neural network **built entirely from scratch using only Python and NumPy** for binary classification. We used the **Breast Cancer Wisconsin (Diagnostic)** dataset to classify tumors as benign or malignant.

The primary goal was to gain a fundamental understanding of neural networks, including:
* Forward Propagation
* Mean Squared Error (MSE) Loss Computation
* Backpropagation
* Gradient Descent Training
* Model Evaluation & Visualization

## Data Preparation 📊

* **Dataset:** Breast Cancer Wisconsin (Diagnostic) dataset from the UCI Machine Learning Repository.
* **Feature Selection:** We employed several statistical methods (Correlation, Variance-Weighted Score, Fisher Score, Mean Difference) to identify the **two most informative features** out of the original 30. The selected features are **`concave_points3`** and **`perimeter3`**.
* **Preprocessing:**
    * Target variable ('B'/'M') encoded as 0/1.
    * Selected features were **normalized** (zero mean, unit variance).
    * The dataset was **balanced** via undersampling to ensure an equal number of benign (0) and malignant (1) samples.
    * The balanced data was split into **80% training** and **20% testing** sets, maintaining the 50/50 class balance in both.

## Network Architecture 🏗️

* **Input Layer:** 2 neurons (corresponding to the selected normalized features: `concave_points3`, `perimeter3`).
* **Hidden Layer:** Configurable number of neurons (4 used in the primary run), with options for **Sigmoid, ReLU, or Tanh** activation functions.
* **Output Layer:** 1 neuron with a **Sigmoid** activation function to produce a binary classification output (0 or 1).

## Implementation Details ⚙️

* Weights were initialized randomly using methods appropriate for the chosen activation function (Xavier/Glorot for Sigmoid/Tanh, He for ReLU). Biases were initialized to zero.
* Forward propagation was implemented using standard matrix operations and activation functions.
* Loss was computed using **Mean Squared Error (MSE)**.
* Backpropagation was manually implemented to calculate the gradients of the loss with respect to weights and biases.
* Parameters were updated using basic **gradient descent**.
* Training was performed for a specified number of epochs (e.g., 1000) with a defined learning rate (e.g., 0.05).

## Results & Visualization 📈📉

* The network trained successfully, showing a decrease in MSE loss over epochs.
* On the balanced test set, the model (using 4 hidden neurons and Sigmoid activation) achieved an accuracy of **94.19%**.
* Visualizations generated include:
    * **Training Loss Curve:** Showing MSE loss per epoch.
    * **Decision Boundary:** A 2D plot showing the classification regions learned by the model in the normalized feature space, along with training and synthetic test data points.

## Team Collaboration 🤝

Each member contributed to different components of the network implementation and analysis:
* Caine Ivan Bautista
* Jemar John Lumingkit

*(Specific contributions can be detailed here if desired)*

## How to Run ▶️

1.  Clone the GitHub repository:
    ```bash
    git clone https://github.com/KINGSTING/csc173_Activity_01_Neural_Network_from_Scratch.git 
    ```
    *(Please replace `https://github.com/KINGSTING/csc173_Activity_01_Neural_Network_from_Scratch.git` with the actual URL)*
2.  Ensure you have the necessary libraries installed (`ucimlrepo`, `numpy`, `pandas`, `matplotlib`, `seaborn`). You can use the `pip install` command provided in the notebook.
3.  Open the Jupyter notebook (`CSC173_Activity1.ipynb`) in an environment like Jupyter Lab, VS Code, or Google Colab.
4.  Run all cells sequentially.
5.  Observe the printed outputs (accuracy) and explore the generated training loss plot and decision boundary visualizations.

## Summary ✨

This activity provided valuable hands-on experience in constructing a neural network from the ground up, reinforcing core concepts without reliance on high-level machine learning libraries. Through collaborative development, we successfully built, trained, and visualized a binary classifier, demonstrating a practical understanding of fundamental AI principles.

**Video Presentation:** [Link to Google Drive Video](https://drive.google.com/file/d/1hp77d9IUQeOedJHwJN3LTnWwP_vlcXzp/view?usp=sharing)
