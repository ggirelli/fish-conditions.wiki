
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

## Score interpretation

The current implementation uses as score the **sum** of the fraction of *good* oligos (unfolded & hybridized) in a probe. As such, dividing the score by the number of oligos provides the average fraction of *good* oligos at given hybridization conditions.

For example, a score of 18.56 for a prove of 24 oligonucleotides means that on average only 77.33% of each oligo will be properly hybridized.

```
18.56 / 24 = 0.7733
```

Previous implementation focused on the **minimum** score of a probe, instead of the sum. The old approach resulted in lower averages, triggering the implementation of a new approach that could take all oligos into account at the same time.

