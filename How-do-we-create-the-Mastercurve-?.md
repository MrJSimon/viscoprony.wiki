Each temperature line segment related to the storage modulus over a range of frequencies is assumed to have the following shape as done in [1]
```math
E'(\omega) = \textrm{a}\hspace{1mm}\textrm{tanh}\left(\textrm{b}\hspace{1mm}\left(\textrm{log}\left(\omega\right)\hspace{1mm}+\hspace{1mm}\textrm{c}\right)\right)\hspace{1mm}+\hspace{1mm}\textrm{d}
```
Where $`\omega`$ is measured in rad/s.
The objective is therefore to fit a, b, c and d using a non-linear minimization scheme. The objective function is stated as follows

```math
O = |\textrm{Y}_{\textrm{pred}} - \textrm{Y}|
```

In a scenario where you have n-amount of temperature line segments one would have to fit n-amount of curves equivalent to a total of 4N constants. 
Below figure illustrates the fitting procedure

<p align="center"> <img src="https://github.com/MrJSimon/viscoprony/blob/main/docs/images/ShiftfactorVsTemperatures.png?raw=true" alt="Shift Factors" width="70%"> </p> ```


<div align="center">
![Figure_1_tanh_model_fit](uploads/35e0dac169994133b3cff0cd31bc450c/Figure_1_tanh_model_fit.png)
</div>

The next step is to generate the \underline{mastercurve}. Everything is shifted to the left relative to the first tanh curve with the lowest temperature (The first/top red line in the above figure). In some scenarious the curves may not overlap from one temperature to the next, and in some they may.
These two cicrumstances may present themselves in the same data-set, this predicament is accounted for in the code and illustrate in the below figure.

<div align="center">
![tanh_concept](uploads/8ad14292efc089bc7404953b7f5b90ce/tanh_concept.png)
</div>
 
The end result is a vector containing the n-amout of shiftfactors - denoted shift.
To shift the data to any given reference temperature, we locate the index associated with the n'th temperature of interest.

```math
\textrm{S}_{\textrm{Tref}} = \textrm{S}/\textrm{S}[\textrm{n}_\textrm{Tref}]
```

The final - product / shifted relative to [-40,20,80] degree celcius can be seen in the below images

<div align="center">
![tanh_shifted_master_neg40](uploads/17bf5a57818ad48ea0a2e0f78fb66be0/tanh_shifted_master_neg40.png){width=33%}
![tanh_shifted_master_20](uploads/dedae764355448d88f84f734a0fccef0/tanh_shifted_master_20.png){width=33%}
![tanh_shifted_master_80](uploads/b5693c939a2608ab7515a5d05f50ac8f/tanh_shifted_master_80.png){width=33%}
</div>

references:
<br>
[1] "Prediction of modulus at various strain rates from dynamic mechanical analysis data for polymer matrix composites"
<br>
by Steven Eric Zeltmann, Keerthana A. Prakash, Mrityunjay Doddamani, Nikhil Gupta
