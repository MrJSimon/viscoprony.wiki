Each temperature line segment related to the storage modulus over a range of frequencies is assumed to have the following shape as done in [1]
```math
E'(\omega) = \textrm{a}\hspace{1mm}\textrm{tanh}\left(\textrm{b}\hspace{1mm}\left(\textrm{log}\left(\omega\right)\hspace{1mm}+\hspace{1mm}\textrm{c}\right)\right)\hspace{1mm}+\hspace{1mm}\textrm{d}
```
E'(\omega) = a \, \tanh\left(b \, \left(\log(\omega) + c\right)\right) + d

Where $`\omega`$ is measured in rad/s.
The objective is therefore to fit a, b, c and d using a non-linear minimization scheme. The objective function is stated as follows

```math
O = |\textrm{Y}_{\textrm{pred}} - \textrm{Y}|
```

In a scenario where you have n-amount of temperature line segments one would have to fit n-amount of curves equivalent to a total of 4N constants. 
Below figure illustrates the fitting procedure

<p align="center"> <img src="https://github.com/MrJSimon/viscoprony/blob/main/docs/images/tanh_modelfit.png?raw=true" alt="model fit illustration" width="60%"> </p> 

The next step is to generate the **Mastercurve**. Everything is shifted to the left relative to the first tanh curve with the lowest temperature (The first/top red line in the above figure). In some scenarious the curves may not overlap from one temperature to the next, and in some they may.
These two cicrumstances may present themselves in the same data-set, this predicament is accounted for in the code and illustrate in the below figure.

<p align="center"> <img src="https://github.com/MrJSimon/viscoprony/blob/main/docs/images/ExtrapolationInterpolationConcept.png?raw=true" alt="Extrapolation Interpolation concept" width="90%"> </p> 
 
The end result is a vector containing the n-amout of shiftfactors - denoted shift.
To shift the data to any given reference temperature, we locate the index associated with the n'th temperature of interest.

```math
\textrm{S}_{\textrm{Tref}} = \textrm{S}/\textrm{S}[\textrm{n}_\textrm{Tref}]
```

The final - product / shifted relative to the temperature of interest can be seen in the below images

<p align="center"> <img src="https://github.com/MrJSimon/viscoprony/blob/main/docs/images/shiftedtanhconceptcurve.png?raw=true" alt="Extrapolation Interpolation concept" width="60%"> </p> 

references:
<br>
[1] "Prediction of modulus at various strain rates from dynamic mechanical analysis data for polymer matrix composites"
<br>
by Steven Eric Zeltmann, Keerthana A. Prakash, Mrityunjay Doddamani, Nikhil Gupta
