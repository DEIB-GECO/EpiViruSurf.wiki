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

<p align="center">
<img src="images/ex4_epitope.jpg" width="800">
</p>

<p align="center">
<img src="images/ex4_analysis.jpg" width="800">
</p>

### Comparing SARS-CoV-2 and MERS-CoV data

Cross-reactive epitopes (CREs) are epitope regions on the antigen surface 
that are shared/similar among viruses; they can be bound or neutralized by the same antibodies. 
The comparison of potential cross-reactive epitopes may provide an opportunity for the development of new vaccines and could protect against future zoonotic coronaviruses.
[Alharbi et. al., 2021](https://doi.org/10.1016/j.jksus.2020.101335) present a comparison of the M protein of SARS-CoV-2 with its counterpart Middle East respiratory syndrome coronavirus (MERS-CoV), which is another species of betacoronaviruses.
A total of four B-cell epitopes were predicted by Alharbi et. al. using [BepiPred](http://www.cbs.dtu.dk/services/BepiPred/) method in IEDB;
specifically, two for SARS-CoV-2 and two for MERS-CoV. 
By retrieving the coordinates of the target epitopes -- shown in the following table -- we can use EpiSurf in its Mode 1 to show the statistics of SARS-CoV-2 and MERS-CoV epitopes in the specific Saudi Arabian population. 


<p align="center">
<img src="images/ex5_table.jpg" width="800">
</p>


We used EpiSurf to customize MERS-CoV epitopes by using the following query to define the target population: 

```Sequence population search condition: host_taxon_name: ["homo sapiens"], taxon_name: ["middle east respiratory syndrome-related coronavirus"]````
leading to select a total of 732 sequences. 

Then, in the "New custom epitopes" panel we define:
* the first MERS epitope by using the following query: ```Epitope search condition: protein: "membrane protein", epitope_name: "1. MERS-CoV_0", position_range: [180,188]``` 
* the second MERS epitope by using: ```Epitope search condition: epitope_name: "2. MERS-CoV_0", protein: "membrane protein", position_range: [[200,211]]````

On the other hand, we decide to use EpiSurf GISAID to customize SARS-CoV-2 epitopes since EpiSurf GISAID contains a higher number of SARS-CoV-2 viral sequences. This is the query that we made to select the population: Sequence population search condition: host_taxon_name: ["homo sapiens"], country: ["saudi arabia"] and now we have 957 sequences. Then, in the “New custom epitopes” we define the first SARS-CoV-2 epitope by using this query: Epitope search condition: protein: "m (membrane glycoprotein)", epitope_name: "1.SARS-CoV2_SA_0", position_range: [[183,189] and we define the second SARS-CoV-2 epitope by using this query: Epitope search condition: epitope_name: "2. SARS-CoV2_SA_0", protein: "m (membrane glycoprotein)", position_range: [[200,217]].
The next figure shows the statistics for the epitopes. The results revealed that these epitopes have zero to very low MUT SEQ RATIO which indicates that these epitopes are conserved across this target population which might leads the researchers to do further investigations about the performance of these epitopes.

<p align="center">
<img src="images/ex5_created_epitopes.jpg" width="800">
</p>


