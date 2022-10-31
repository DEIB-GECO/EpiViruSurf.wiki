Aiming to pave the way for designing novel vaccine candidates, [Rakib et al., 2020](https://www.mdpi.com/1420-3049/25/21/5088) propose to focus on epitopes located along the nucleocapsid (N) protein, 
especially for its high conservancy and dominant/long-lasting immune response (previously reported against SARS-CoV (see [Peng et al., 2006](https://www.sciencedirect.com/science/article/pii/S0042682206002054?via%3Dihub) and infectious bronchitis virus (see [Seah et al., 2000](https://www.sciencedirect.com/science/article/pii/S0378113500002029?via%3Dihub)). 


From an immunological point of view, 
vaccine development has historically relied mostly on B-cell immunity, but recent discoveries (see [Gilbert, 2011](https://onlinelibrary.wiley.com/doi/full/10.1111/j.1365-2567.2011.03517.x)) revealed that T-cell epitopes are also promising, leading to a more long-lasting immune response mediated by CD8+ T-cells (thus recognizing viral peptides in the MHC class I area).

By using EpiViruSurf in its [Mode 2](IEDB-Epitopes-without-counts) we may perform a search on the updated corpus of IEDB deposited epitopes and then test their conservancy on selected populations.
Drop-down menus may be employed to select epitopes:
* on the protein = N (nucleocapsid phosphoprotein), 
* with assay type = T cell, and 
* hla restriction = HLA class I.

We then recommend selecting a high response frequency for positive assays (at least 0.2). 

Alternatively, one could select specific alleles from the 'hla restriction' menu and test epitopes only on a population of sequences from hosts that exhibits such alleles (in a statistically significant way).

Suppose we are observing the Italian population of sequences from the Campania region (to date, most Italian sequences were sequenced here and GISAID depositions are ~15k, as of May 9th, 2021).
From EpiViruSurf-GISAID we perform the following query ```Sequence population search condition: host_taxon_name: ["homo sapiens"], taxon_name: ["severe acute respiratory syndrome coronavirus 2"], region: ["campania"]```

From the [Allele Frequency Net Database web portal](http://www.allelefrequencies.net/) we gather that the most present (above a 40% threshold) alleles in 'Italy South Campania Region' are:
* DRB1\*11 (49.6\%), 
* A\*02 (43.0%), 
* C\*07 (41.7%).

In EpiViruSurf-GISAID, in the epitope search we add these conditions:
```Epitope search condition: protein: ["N (nucleocapsid phosphoprotein)"], assay_type: ["T cell"], hla_restriction: ["HLA-A*02:01","HLA-C*07:01","HLA-C*07:02"]```

Note that we find no occurrence of T cell assay epitopes restricted to HLA-DBR1\*11. However, we do find 20 ones restricted to HLA-A\*02 and 7 ones restricted to HLA-C\*07 (with two different subtypes).





For observing the distribution of mutations over such epitopes we switch to [Mode 3](IEDB-Epitopes-with-counts), which preserves our previous selections.
By applying the epitope search, we obtain the table shown in the figure below, where we appreciate the total of 25 epitopes (note that two of these, IEDB 1309129 and 1309136 match multiple 'HLA restriction' filter conditions). Out of these, 13 of them exhibit a green mark, as their response frequency (for positive assays) is above the 0.2 threshold, whereas the other 12 show a red mark, meaning that users should carefully consider the statistics, as they may not be meaningful in the selected population.

We also note that the most mutated epitope (ID 2802) has almost 4900 amino acid changes in the Campania population, most of which are of type L139F (also reported to modify protein flexibility and stability, see [Rahman et al., 2021]( https://doi.org/10.1002/jmv.26626)). The use of this epitope should certainly require more investigation.





<p align="center">
<img src="images/fig4.jpg" width="800">
</p>
