
EpiViruSurf provides users with the maximum flexibility in building groups using filters on metadata.
It also provides statistics of amino acid changes exhibited by the sequence in the specific range of selected epitopes. 

We would like our users to use EpiViruSurf in the correct way, without taking results _as is_ but by considering all the contextual information. 
Please always check that the epitope has been tested on the observed population.
Please also consider the known source of bias impacting sequence counts.


## Disclaimer for using predicted epitopes

**Mode 1**

Please mind that for appropriate use of EpiViruSurf, users should keep in mind that purely position-based considerations are especially useful for B-cell assay epitopes. For T cell/MHC ligand assay, users should consider also HLA restrictions on target populations.

The custom epitope functionality may be exploited in any case, but we invite users to conduct deeper investigation when using epitopes for T cell /MHC ligand assays having a low response frequency (e.g., below 0.2).

**Mode 3**

When T-cell/MHC ligand epitopes are concerned, users should consider the percentages of MUT SEQ RATIO with care, ensuring that the HLA restriction is appropriate for the observed population (by checking population alleles databases, e.g., http://www.allelefrequencies.net/).
For correctly interpreting the meaning of the MUT SEQ RATIO field, we use a color code:
* GREEN: denotes epitopes that have been derived by B-cell assays and/or by T-cell/MHC ligand assays with a positive assay response frequency >= 0.2
* ORANGE: denotes epitopes that have been derived by reliable assays (i.e., B-cell assays or T-cell/MHC ligand assays with response frequency >= 0.2) but also by less reliable assays (i.e., T-cell/MHC ligand assays with response frequency < 0.2)
* RED: denotes epitopes that have been derived by T-cell/MHC ligand assays with a positive assay response frequency < 0.2




## Sequences counts known sources of bias

### Uneven rates of sequencing across locations

Rates of sequencing between locations are highly variable; this may complicate comparisons between groups representing different geographical areas. When performing statistical tests, the uncertainty due to different sampling rates should be taken into account.

### Greater sequencing of older samples

As it happens with all sequencing data, there is a delay between:
* when the sample was acquired from the host organism, 
* when the sample was processed and sequenced (calculating the consensus sequence), 
* when the data is released to public databases (VirusViz reads data contained in ViruSurf, which performs a further step of integration). 
The resulting time gap ultimately means that the most recent data often contains very few samples, severely limiting its reliability.

### Sequencing techniques

Sequencing techniques can heavily bias this sampling. For instance, the majority of B.1.1.7 genomes identified in the United States to date were identified by S-gene target failures (SGTF) in community-based diagnostic PCR testing. SGTF indicates a deletion mutation that is one of several mutations able to distinguish the B.1.1.7 from other SARS-CoV-2 strains. 

***






These indications were inspired by outbreak.info, for which we kindly acknowledge all its authors:

_Julia L. Mullen, Ginger Tsueng, Alaa Abdel Latif, Manar Alkuzweny, Marco Cano, Emily Haag, Jerry Zhou, Mark Zeller, Nate Matteson, Kristian G. Andersen, Chunlei Wu, Andrew I. Su, Karthik Gangavarapu, Laura D. Hughes, and the Center for Viral Systems Biology_ 
**outbreak.info**. Available online: [https://outbreak.info/](https://outbreak.info/) (2020)
