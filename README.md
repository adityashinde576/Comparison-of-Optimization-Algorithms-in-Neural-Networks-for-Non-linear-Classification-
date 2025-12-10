# Neural Network Optimizers Comparison (NumPy Implementation)

This project implements a 2-class neural network from scratch using NumPy and compares the performance of different optimization algorithms:

- Gradient Descent (GD)  
- Momentum  
- RMSProp  
- Adam  

The model is trained on the make_moons dataset and learns a non-linear decision boundary.  
The goal of this project is to help understand how different optimizers affect convergence speed and training stability.

---

## Project Features

- Custom implementation of:
  - Forward propagation
  - Backward propagation
  - Softmax activation
  - Cross entropy loss  
  - Parameter initialization  
- Optimization algorithms:
  - Gradient Descent  
  - Momentum  
  - RMSProp  
  - Adam  
- Visualization of loss curves for comparison  
- Implemented using pure NumPy (no deep learning frameworks)

---

## Neural Network Architecture
Input Layer: 2 neurons (x1, x2)
Hidden Layer: 10 neurons (tanh activation)
Output Layer: 2 neurons (softmax activation)

Loss function: Categorical Cross-Entropy

---

## Run Instructions

Follow these steps to run the project:

### 1. Install required Python libraries

```bash
pip install numpy matplotlib scikit-learn

Run the script
If your file is named main.py, run:

python main.py
Folder Structure (Recommended)
optimizer-comparison/
│
├── main.py
└── README.md
