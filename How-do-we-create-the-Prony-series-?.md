## **Maxwell generalized equations**

When using the mastercurve in numerical modelling, it is customary to fit a Prony series to the shifted data. The storage- and loss modulus can be described using the following relations

```math
E^{\prime}(\omega) = E_0\left[1 - \sum_{i=1}^{N} e_i^P \right] + E_0 \sum_{i=1}^{N} \frac{e_i^P \tau_i^2 \omega^2}{1 + \tau_i^2 \omega^2}
```

```math
E^{\prime\prime}(\omega) = E_0 \sum_{i=1}^{N} \frac{e_i^P \tau_i \omega}{1 + \tau_i^2 \omega^2}, \quad e_i^p = \hat{e}_i\lambda/\sum_{i=1}^{N}\hat{e}_i
```
<br>

Where $\omega$ is measured in [rad/s] and $N$ is the number of terms in the Prony series. <br> Please note when including the substitution, ensures that ensures $\sum_{i=1}^{N} e_i^p \leq 1$.

## **Number of Prony series terms**
This program utilizes the number of logarithmic decades by computing the ratio between the largest to smallest angular frequency in the $\log_{10}$ domain,
to determine the required $N$-number of terms

```math
N = \textrm{int}\left(\frac{\log_{10}(\omega_{\max})}{\log_{10}(\omega_{\min})}\right)
```

Please note that a single Prony series have two associated terms. 

```math
e_i^P, \hspace{2mm} \tau_i
```

meaning the number of unknown coefficients to be determined are

```math
\textrm{n}_{\textrm{prony}} = 2N 
```
## **Determining the relaxation times**
We assume that the relaxation times $\tau_i$ can be **predetermined** based on the angular frequency range of the input data $\omega$:  

$$
\tau_{\min} = \log_{10}\left(\frac{2\pi}{\max(\omega)}\right), \quad \tau_{\max} = \log_{10}\left(\frac{2\pi}{\min(\omega)}\right)
$$

The relaxation times $\tau_i$ are then evenly spaced in log-space between $\tau_{\min}$ and $\tau_{\max}$

$$
\tau_i = \mathrm{logspace}(\tau_{\min}, \tau_{\max}, N)
$$

## **The optimization problem**
The objective is to determine a set of $\hat{e}_i$, $\lambda$ and $E_0$ that yields the smallest possible difference between the prediction statement and the actual data. <br>
The objective function is, including the boundary conditions, stated as follows

```math
O = \sum_{j=1}^{k} \left[\frac{E^{\prime} - E^{\prime}_{\mathrm{p}}}{\max(E^{\prime})}\right]^2 +
                   \left[\frac{E^{\prime\prime} - E^{\prime\prime}_{\mathrm{p}}}{\max(E^{\prime\prime})}\right]^2
```
<br>

$$
\max(\omega)^{-1} \leq \hat{e}_i \leq \min(\omega)^{-1}
$$

$$
0 \leq \lambda \leq 1
$$

$$
\frac{1}{2}\min(E^{\prime}) \leq E_0 \leq 3\max(E^{\prime})
$$

The objective function is weighted equally between the storage- and loss modulus. However, one can include a regularization term or remove either $E'$ or $E''$ if of interest. The minimization/optimization is performed using a differential evolutionary algorithm developed by [1] and contributed to [2].


### 📖 References
[1] *scipy.optimize.differential_evolution – SciPy documentation*,  
[https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.differential_evolution.html](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.differential_evolution.html)

[2] *Differential Evolution – A Simple and Efficient Heuristic for Global Optimization over Continuous Spaces*,  
by Rainer Storn and Kenneth Price. [Springer Link](https://link.springer.com/article/10.1023/A:1008202821328)  

