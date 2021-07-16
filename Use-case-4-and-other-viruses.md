The focus of EpiSurf is on SARS-CoV-2, however, variation over epitopes of other viral species may be analyzed. 
In this page, we would like to provide a view on the possibility of using EpiSurf on different viruses rather than SARS-CoV-2.

### Example on Dengue virus 1 (Example 4 in manuscript)

[Chen et al., 2017](https://virologyj.biomedcentral.com/articles/10.1186/s12985-017-0856-8) generated 12 monoclonal antibodies as experimental candidates to develop antibodies neutralizing Dengue Virus serotype 1 (DENV-1). 
They define an epitope on the domain III of the DENV-1 E protein, spanning from residues 346 and 360 with the sequence TQNGRLITANPIVTD, deemed as a highly conserved region among different genotypes of DENV-1.

The conservation of the epitope can be checked against EpiSurf sequences.
We restrict our search to Dengue Virus~1 sequences deposited on Genbank that were collected from human hosts before October 2017 (matching the publication date of the work from Chen et al.).
We also select only complete sequences to ensure the accuracy of the variation calling algorithm, thus retrieving a total of 1,665 sequences.
By using Mode 1 of EpiSurf (Custom Epitopes), we then build the target epitope on the E protein with the range 346-360. 
As a result, we obtain that 64 of the sequences exhibit at least one mutation (_MUT FREQ_ of 1.06), representing the 3.84% of the total set (_MUT SEQ RATIO_).

Chen et al. perform multiple sequence alignment of residues corresponding to the proposed epitope, thereby showing that it contains three conserved residues, namely G349, R350, P356.
By using the ''Epitope mutation statistics'' panel, we can check if any mutation occurs at these specific positions; specifically, we find only one sequence with the G349D substitution and one with the P356H substitution. 
We can also confirm the presence of L351V, an additional amino acid substitution mentioned by Chen et al., appearing in two sequences. 
Incidentally, we notice that the mutation T346I,
not mentioned in their work,
is the most present in the dataset 
(29 sequences)
and could thus be further investigated.

###
