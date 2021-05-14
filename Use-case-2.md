Aiming to pave the way for designing novel vaccine candidates, Rakib et al.~\cite{rakib2020epitope} propose to focus on epitopes located along the nucleocapsid (N) protein, 
especially for its high conservancy and dominant/long-lasting immune response (previously reported against SARS-CoV~\cite{peng2006long} and infectious bronchitis virus~\cite{seah2000localization}). 


From an immunological point of view, 
vaccine development has historically relied mostly on B-cell immunity, but recent discoveries~\cite{gilbert2012t} revealed that T-cell epitopes is also promising, leading to a more long-lasting immune response mediated by CD8+ T-cells (thus recognizing viral peptides in the MHC class I area).
By using EpiSurf in its Mode 2 we may perform a search on the updated corpus of IEDB deposited epitopes and then test their conservancy on selected populations.
Drop-down menus may be employed to select epitopes on the \textit{protein = N (nucleocapsid phosphoprotein)}, with \textit{assay type = T cell}, and \textit{hla restriction = HLA class I}.
We then recommend selecting a high response frequency for positive assays (at least 0.2). Alternatively, one could select specific alleles from the \textit{hla restriction} menu and test epitopes only on a population of sequences from hosts that exhibits such alleles (in a statistically significant way).

%Sequence population search condition: host_taxon_name: ["homo sapiens"], taxon_name: ["severe acute respiratory syndrome coronavirus 2"], region: ["campania"]
%Epitope search condition: protein: ["N (nucleocapsid phosphoprotein)"], assay_type: ["T cell"], hla_restriction: ["HLA-A*02:01","HLA-C*07:01","HLA-C*07:02"]

Suppose we are observing the italian population of sequences from Campania region (to date, most italian sequences were sequenced here and GISAID depositions are \added{~15k, as of \accessDate}).
From the Allele Frequency Net Database web portal~\cite{gonzalez2020allele}) we gather that the most present (above a 40\% threshold) alleles in `Italy South Campania Region' are DRB1*11	(49.6\%), A*02 (43.0\%), and C*07 (41.7\%).
In EpiSurf we find no occurrence of T cell assay epitopes restricted to HLA-DBR1*11. However, we do find 20 ones restricted to HLA-A*02 and 7 ones restricted to HLA-C*07 (with two different subtypes).
%By filtering > 0.2 response frequency we obtain 13 epitopes.
For observing the distribution of mutations over such epitopes we switch to Mode 3, which preserves our previous selections.
By applying the epitope search, we obtain the table shown in Figure~\ref{fig:ex2}, where we appreciate the total of 25 epitopes (note that two of these, IEDB 1309129 and 1309136 match mutiple HLA restriction filter conditions). Out of these, 13 exhibit a green mark, as their response frequency (for positive assays) is above the 0.2 threshold, whereas the other 12 show a red mark, meaning that users should carefully consider the statistics, as they may not be meaningful in the selected population.
We also note that the most mutated epitope (ID 2802) has almost \added{4900} amino acid changes in the Campania population, most of which are of type L139F (also reported to modify protein flexibility and stability~\cite{rahman2021evolutionary}). The use of this epitope should certainly require more investigation.





<p align="center">
<img src="images/fig4.png" width="800">
</p>
