
Before starting the analysis, the setting are showed and, after pressing "**q**", the user has the option to either review the settings again (**s**), abort the analysis (**a**) or confirm the settings and start the run (**y**).

### Consult help page

Run `find_fish_conditions.single_probe.sh -h` or `find_fish_conditions.sh -h` for single- or multi-probe manual, respectively.

### Single probe evaluation

Use `find_fish_conditions.single_probe.sh -i input.fa -o output_dir/` to run the default parameters over a single probe fasta file.

### Multi-probe evaluation

Use `find_fish_conditions.sh -i input.fa -o output_dir/` to run the default parameters over a single probe fasta file.

### Multi-probe harmonization

Use `find_fish_conditions.sh -i input.fa -o output_dir/ --harmonize` to run the default parameters over a single probe fasta file.

## First run

Plot generation is implemented in R and requires the R packages `argparse` and `ggplot2`. The script automatically checks for the packages, and tries to automatically install them, providing help in manually installing them if the automatic installation fails.

## Probe pattern

The script help page reports:

```
  -r pattern      Regular expression for probe name identification.
                  Note: the regular expression output should be a substring of
                        the input fasta header.
                  Default: s/^[>\ ]*([^:]*):.*/\\1/
```

Specifically, the pattern is a so-called **regular expression**. This regular expression is fed to `sed` (Stream EDitor) that applies it to all fasta headers in the input fasta file. The output is sorted and uniqued, and used to identify the probes in the input.

Specifically, <u>the regular expression output MUST be a substring of the input fasta header</u>. That is because the probe name extracted by sed is then searched for in the input fasta, and matched to the headers to identify oligos belonging to different probes.

In this way, the user has almost complete flexibility in preparing the fasta headers, with the only requirement being that the probe name should be a contigous substring of the header.

## Score interpretation

**Since version v1.1.1, a normalized score is automatically computed.**

The current implementation uses as score the **sum** of the fraction of *good* oligos (unfolded & hybridized) in a probe. As such, dividing the score by the number of oligos provides the average fraction of *good* oligos at given hybridization conditions.

For example, a score of 18.56 for a prove of 24 oligonucleotides means that on average only 77.33% of each oligo will be properly hybridized.

```
18.56 / 24 = 0.7733
```

Previous implementation focused on the **minimum** score of a probe, instead of the sum. The old approach resulted in lower averages, triggering the implementation of a new approach that could take all oligos into account at the same time.

## Output file

In the single-probe output folder, there are three main output files:

The `picked.tsv` file contains a number of information for each probe:
- **hybr**: hybridization (H1 or H2).
- **probe**: probe name.
- **score**: optimal condition score (non-normalized).
- **h%FA**: %Fa to be used with default hybridization temperature.
- **Th**: default hybridization temperature.
- **o%FA**: default %FA.
- **To**: hybridization temperature to be used with default %FA.
- **Na**: default Na+ concentration.
- **probe_conc**: default probe concentration.

Thus, the user can choose whether to perform the hybridization with the default %FA or temperature of hybridization, and pick the appropriate conditions.

Also, the `temp_score.tsv` file contains four columns: temperature steps, calculated score, normalized score and hybridization. This is useful to study the behavior of a probe in the explored temperature range. The results are also plotted to `temp_score.pdf` for easier access.

Finally, H1 and H2 melt_curve.optimal.pdf files provide a summary of the oligos behavior at the optimal conditions.
