ProtRank is a Python package for differential abundance analysis of proteomics data. 

Input: Counts measured in a shotgun proteomics experiment and a set of pairs of samples of interest as input.

Output: A list of peptides ranked by their differential expression score together with estimates of the logarithmic fold change (LFC) and the false discovery rates (FDR) for each of them.

Usage:
1) ProtRank can be loaded in Python with `import ProtRank`.
2) The provided sample_dataset.dat can be loaded with `dataset = ProtRank.load_data('sample_dataset.dat')`. This dataset contains synthetic data for 2000 peptides and two conditions (A and B), each condition with four independent samples.
3) To compare the peptide abundance between A and B, we can define the set of comparisons as
`what_to_compare = [[['A1', 'B1'], ['A2', 'B2'], ['A3', 'B3'], ['A4', 'B4']]]`.
If there is a good reason why the behavior in samples A1, A2, B1, B2 could be different from the behavior in samples A3, A4, B3, B4, this set of comparisons can be correspondingly divided in two groups as `what_to_compare = [[['A1', 'B1'], ['A2', 'B2']], [['A3', 'B3'], ['A4', 'B4']]]`.
This is the reason why the previous set of comparisons is enclosed in double brackets: ProtRank makes it possible to search for heterogeneous differential expression, so if all samples are expected to actually behave in the same way, this has to be indicated by creating a group that explicitly involves all pairs of comparisons.
4) The differential expression analysis is then run (with default parameters) using `significant = ProtRank.data_stats(dataset, what_to_compare)`. The results are saved in a file whose name starts with 'prs' (which stands for ProtRank Scores).
5) The returned set of significantly changing peptides can be conveniently plotted using 
`ProtRank.plot_lfc(dataset, what_to_compare, description, significant`.

