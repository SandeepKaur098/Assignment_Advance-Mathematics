# Probability Density Function Learning Assignment

**Student Roll Number:** 102483081

## Methodology
In this assignment, I transformed the NO2 feature from the India Air Quality dataset using a non-linear model parameterized by my university roll number. 

1. **Transformation**: Used the function $z = x + a_r \sin(b_r x)$ where $a_r = 0.05$ and $b_r = 0.6$.
2. **Parameter Estimation**: Used the `scipy.optimize.curve_fit` library to learn the parameters of the PDF $\hat{p}(z) = c \cdot e^{-\lambda(z-\mu)^2}$. This was achieved by fitting the model to a density histogram of the transformed data.

## Results

### Learned Parameters
| Parameter | Value |
| :--- | :--- |
| **Lambda ($\lambda$)** | 0.00334188 |
| **Mu ($\mu$)** | 19.71702539 |
| **C** | 0.03183454 |

### Visualization
![Result Graph](result_graph.png)