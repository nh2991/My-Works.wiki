# Final Note

## Concept of allocation of stocks.

### Definition
$$R_t = \frac{P_t - P_{t-1}}{P_{t-1}}$$. The change of prices, so that it is return.  
$\bar{R_i} = \frac{1}{n} \sum^n_{i=1} R_{it}, \sigma_i^2 = \frac{1}{n-1} \sum^n_{i=1} (R_{it} - \bar{R_i})^2$.  
$Cov(R_i, R_j) = \sigma_{ij} = \frac{1}{n-1} \sum^n_{i=1} (R_{it} - \bar{R_i}) (R_{ji} - \bar{R_j})$.  
  
Then, what we want to do?  
$\min V(x_A R_A + x_B R_B)$ subject to $x_A + x_B = 1$.  
$\rightarrow$ so that we want to find the variance as small as possible.  
  
Let $x_B = 1 - x_A$, then  
$x_A^2 V(R_A) + (1-x_A)^2 V(R_B) + 2x_A (1-x_A) Cov(R_A, R_B)$.  
  
$\frac{\partial \mathcal{Q}}{\partial x_A} : 2x_A V(R_A) - 2 (1-x_A) V(R_B) + (2 - 4x_A) Cov (R_A, R_B) = 0$.  
$\rightarrow ~ x_A V(R_A) - (1-x_A) V(R_B) + (1 - 2x_A) Cov (R_A, R_B) = 0$.  
$\rightarrow ~ x_A [V(R_A) + V(R_B) - 2 Cov (R_A, R_B)] - V(R_B) + Cov (R_A, R_B) = 0$.  
$\therefore ~ x_A = \frac{V(R_A) - Cov (R_A, R_B)}{V(R_A) + V(R_B) - 2 Cov (R_A, R_B)}$.  
Also, $x_B = \frac{V(R_B) - Cov (R_A, R_B)}{V(R_A) + V(R_B) - 2 Cov (R_A, R_B)}$.