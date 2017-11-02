<img src="https://github.com/ggirelli/fish-conditions/blob/master/images/fish.png" alt="octocat" />

Our FISH protocol comprises a first hybridization round in which and unlabeled oligo is hybridized to its target, and a second hybridization round where a conjugate oligo is hybridized to the color flap.

### Considerations on the two hybridization steps

Default hybridization conditions are, in general: 300 mM \[Na+] (corresponding to 2xSSC), 1 uM probe concentration, 37 &deg;C and 25% formamide (FA).

For the **first hybridization** (H1), the script will identify the optimal hybridization temperature, i.e., the temperature that will maximize the fraction of **hybridized** (T, as opposed to **dissociated**) and **unfolded** (as opposed to **folded**) oligos (O).

For the **second hybridization** (H2), the script will identify the optimal hybridization temperature, i.e., the temperature that will maximize the fraction of **hybridized** conjugated oligos (C) over **unfolded** color-forward (CF) flaps, while avoiding whole oligo (O) dissociation.

In both cases, a formamide concentration is suggested to shift the optimal temperature to the default one, i.e., the user will be free to decide whether to change the incubation temperature or the formamide concentration in the buffers.
