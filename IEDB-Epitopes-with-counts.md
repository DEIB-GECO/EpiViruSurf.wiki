`Mode 3` (and also [Mode 2](IEDB-Epitopes-without-counts)) takes advantage of the epitopes publicly deposited to IEDB. 

The epitope search interface is exactly the same one as in [Mode 2](IEDB-Epitopes-without-counts) (if the user switches between modes, the choices are kept).
The user can select epitopes by using seven different drop-down menus, representing metadata attributes of epitopes, extracted from IEDB: 
* the protein, 
* the type of experiment performed to predict the epitope, 
* the presence of specific HLA restrictions, 
* if it is linear or discontinuous, 
* the allowed range of response frequency,
* a range of coordinates (i.e., all epitopes overlapping with the coordinate range are selected), 
* the specific epitope identifier within IEDB.

The selection condition is determined as a conjunction of the filters selected in each drop-down menu; the protein and position range accept a single value as a filter, the other attributes accommodate multiple values (intended in disjunction).




This mode adds to Mode 2 the computation of statistics. It is the most sophisticated use of EpiSurf, and requires a heavier computational load on the back-end (therefore, in addition to selecting small populations, users are also suggested to select a small number of epitopes).
The specific feature introduced by this mode is the addition of an amino acid filter, which includes:
* variant position, 
* type, 
* original, 
* alternative amino acid residue.
Its effect is to restrict the calculation of the four statistics only to sequences that exhibit matching amino acid changes. 
Changes may be chosen only among positions that are allowed by the previously set position range filter.

As in [Mode 1](Custom-epitopes), we provide the ''Analyze Substitutions'' functionality to aid users in evaluating the characteristics of amino acid replacements.

As in [Mode 2](IEDB-Epitopes-without-counts), the result table provides links to IEDB or to invoke VirusViz, and entries describing metadata from IEDB; 

As in [Mode 1](Custom-epitopes), the result table provides in the last four entries a quantitative description of sequence changes over each epitope:  

* NUM MUT SEQ: the number of sequences in the selected population that exhibit at least one amino acid change within the epitope position range;
* TOT MUT: the number of total amino acid changes exhibited by the full population of sequences.
* MUT FREQ: the ratio of total variants (2) over the number of mutated sequences (1);
(iv) {\it MUT SEQ RATIO}: 
the ratio of mutated sequences (i) over the total of the selected population.

For this mode, we have designed a mechanism that ensures that users carefully select epitopes to be intersected with the population of interest. 
Indeed, while for B cell epitopes no attention is needed w.r.t. alleles expressed in the population, much concern should be dedicated when T cell or MHC ligand epitopes are targeted. 
In these cases, we recommend considering epitopes with a high response frequency, by setting a threshold -- whose value was suggested by experts to be at least 0.2 -- using the response frequency provided by IEDB. 
We opted to use this threshold with the corrected formula proposed in~\cite{carrasco2015automatic}, being the threshold even more conservative in this case. 
Besides this, users should consider the percentages of \textit{MUT SEQ RATIO} with care, ensuring that the HLA restriction is appropriate for the observed population (by checking suitable population alleles databases, e.g., the Allele Frequency Net Database~\cite{gonzalez2020allele}).
Note that we have assigned a color code to support users in understanding how much they can rely on the observed statistics:
\begin{itemize}[noitemsep,leftmargin=*]
    \item \texttt{green} denotes epitopes that have been derived by B-cell assays and/or by T-cell/MHC ligand assays with a positive assay response frequency $\geq 0.2$;
    \item \texttt{orange} denotes epitopes that have been derived by reliable assays (i.e., B-cell assays or T-cell/MHC ligand assays with response frequency $\geq 0.2$) but also by less reliable assays (i.e., T-cell/MHC ligand assays with response frequency $< 0.2$);
    \item \texttt{red} denotes epitopes that have been derived by T-cell/MHC ligand assays with a positive assay response frequency  $< 0.2$.
\end{itemize}
\color{black}
Similarly to Mode 1, the user may click on {\it NUM MUT SEQ} and {\it TOT MUT} numbers to activate further analysis features.