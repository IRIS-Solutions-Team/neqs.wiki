
# Objective

For a given vector function $F: \ R^n \to R^n$, find $x$ such that $F(x) = 0$. The quasi-Newton family of methods uses the Jacobian in the process, defined as


$$
J \equiv \begin{bmatrix}
\frac{d F_1}{d x_1} & \cdots & \frac{d F_1}{d x_n} \\
& \ddots & \\
\frac{d F_n}{d x_1} & \cdots & \frac{d F_n}{d x_n} \\
\end{bmatrix}
$$

To assess convergence, a vector norm of order $z$ is used, $\\| x \\|: R^n \to R$.




# Pseudocode for a general iterative boilerplate


1. Start with an initial guess, $x^0$, set counter $k = 0$, set $x^{-1} \equiv x^0$

1. If max number of iterations reached, $k >= k_\text{max}$, exit with `ExitStatus.MAX_ITER`

1. Evaluate $y^k = F(x^k)$

1. If tolerance satisfied: function tolerance $\\|y^k\\| < \epsilon_y$ and step tolerance $\\|x^k - x^{k-1}\\| < \epsilon_x$, exit with `ExitStatus.CONVERGED`

1. Try to calculate a new candidate, $x^{k+1}$ based on $x^{k}$, $F$, and $J$; if the attempt results in an exception, exit with `ExitStatus.INVALID`

1. Increase the counter, $k \leftarrow k + 1$

1. Repeat from step 2



# User settings


Setting | Description | Permissible values
---|---|---
`max_iterations` | Max count of iterations, $k_\text{max}$ | Any integer zero or positive
`func_tolerance` | Function tolerance, $\epsilon_y$ | A positive number
`step_tolerance` | Step tolerance, $\epsilon_x$ | A positive number or `float("inf")`
`norm_order` | Order of the vector norm, $z$ | `None`, `1`, `float("inf")`, see help on `scipy.linalg.norm`



# Pseudocode for quasi-Newton step


1. Calculate the unit step (direction), $d^k = - J(x^k)^{-1} \\cdot F(x^k)$

[Implementation: use `scipy.sparse.linalg.spsolve` to evaluate $J(x^k)^{-1} \\cdot F(x^k)$]

2. Optimize the step size, $s^k$ (Skip for now, set $s^k=1$)

3. Calculate a new candidate, $x^{k+1} = x^{k} + s^{k} \\cdot d^{k}$


