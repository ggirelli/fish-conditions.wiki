Tabulated thermodynamic estimates for duplex hybridization, without mismatches, used in the [oligo-melting](http://github.com/ggirelli/oligo-melting/) package are available for: DNA:DNA (Allawi&SantaLucia, Biochemistry(36), 1997), DNA:RNA (or RNA:DNA; Sugimoto N, et al., Biochemistry(34), 1995), and RNA:RNA (Freier SM, et al., PNAS(83), 1986).

Mono- (Na+) and di-valent (Mg2+) ion concentration effects
are well characterized on the melting temperature. Formulas used in [oligo-melting](http://github.com/ggirelli/oligo-melting/) come from the following literature:

* Na+: Owczarzy R, et al., Biochemistry(43), 2004
* Mg2+: Owczarzy R, et al., Biochemistry(47), 2008

Formamide (denaturant) effect is well characterized on the free energy
(based on *m-value* estimates; Wright ES, et al., Appl Environ Microb(80), 2014). Classical model instead predicted -0.72 · [FA%] degC (McConaughy BL, et al., Biochemistry(8), 1969). A nice paper on *m-value*s: Myers JK, et al., Protein Science(4), 1995.

OligoArrayAux (part of UNAFold) is used to study the secondary structure (Markham NR, et al., Bioinformatics, 2008). The software already includes mono- (Na+) and di-valent (Mg2+) ion concentration effects  at the level of free energy.

As formamide effects on secondary structure are not well described in literature, only the classical correction model (McConaugy) is allowed in the current implementation.