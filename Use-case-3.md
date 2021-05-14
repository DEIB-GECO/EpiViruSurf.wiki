
<p align="center">
<img src="images/fig5.png" width="800">
</p>


<p align="center">
<img src="images/fig6.png" width="800">
</p>


%on episurf (normale) 2021-05-02
%Sequence population search condition: taxon_name: ["severe acute respiratory syndrome coronavirus 2"], host_taxon_name: ["homo sapiens"], region: ["texas"]
%Epitope search condition: protein: ["Spike (surface glycoprotein)"], position_range_start: ["677"], position_range_stop: ["677"]
%Amino Acid Variant alternative_amino_acid: ["P"], variant_pos_range_start: ["677"], variant_pos_range_stop: ["677"]
 
In the last months of 2020 there has been interest on studying seven independent lineages circulating in the USA all having a change of the Glutamine (Q) amino acid at position 677 of Spike protein.
These all seemed to have originated and spread in the last few months~\cite{hodcroft2021emergence}.
Q at 677 is more commonly mutated into Histidine (H) -- leading to a non-radical change --
however, in a considerable number of cases (predominantly in Texas) the change to Proline (P) has been observed, being this a radical change (Grantham distance = 76).

According to Hodcroft et al.~\cite{hodcroft2021emergence}, this change should be monitored as 677 is nearby to -- though outside of -- the furin binding pocket (polybasic site), important for S1/S2 cleavage; therefore hypothetically the presence of Proline in this precise spot could influence cleavage of S1/S2.
As this change is radical, with potentially interesting effects, and 
geographically quite delimited,
it serves as a good candidate to be monitored within EpiSurf. 
From our system, we choose the full sequence population of Texas \added{(about 12k sequences, as of \accessDate)},
then -- using Mode 3 -- we select epitopes located on the Spike protein that overlap the 677 position (obtaining 24 results), 
finally we add the condition on the presence on the substitution at 677 into P residue. 
As a result, we observe that all 24 epitopes exhibit \added{369}
%1206 counts as of May 2nd from EpiSurf-GISAID
sequences where such change occurs. 
This set of sequences may be further inspected by clicking on any number in the \textit{TOT MUT} column.
The shown ``Epitope mutation statistics'' functionality can be employed to group by lineage and collection month to
observe -- as  shown in Figure~\ref{fig:ex3a} -- that all such sequences
%1190 counts as of May 2nd from EpiSurf-GISAID
belong to lineage B.1.596
and that the Q677P change has been observed mostly between January and March 2021.
A user may further investigate the selected Texas population by, for example, clicking on the ``VirusViz All Epitopes'' button. The tool opens directly on the distribution of amino acid variants of the Spike protein. From the left menu ``Highlight region'', users may select epitopes one at a time, thereby highlighting a specific position range in the bar plot. Note that immediately from the first visualization it is evident that \added{34\%} of the population exhibits the P681H amino acid change,  feared for impacting antibody recognition of linear SARS-CoV-2 epitopes, reducing class 3 antibody recognition (even if this was only suggested in non-peer reviewed literature~\cite{haynes2021impact} so far). 
The user may then want to remove all epitopes that include this critical position. This may be achieved in the `Regions' page, where epitopes are presented in the form of a list and can be dropped. 
Only two remain: IEDB ID 1313281 (position range 655-679) and 1310485 (position range 666-680).
In the Population page the user may observe that there has been a considerable amount of depositions of sequences collected since 2021. It may be interesting to observe how the variant distributions behave (in terms of percentages) in the initial  months of this year. By building different groups for the first four months of 2021, we produce a comparative visualization shown in Figure~\ref{fig:ex3}. Here we observe that the mutation Q677P decreases its occurrences in percentage, therefore diminishing the concerns on its possible effects on epitopes designed in this position range.
