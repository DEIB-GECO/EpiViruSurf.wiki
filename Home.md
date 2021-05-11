[**EpiSurf**](http://gmql.eu/episurf/) is a Web application for selecting viral
populations of interest and then analyzing how their
amino acid changes are distributed throughout epitopes.

Welcome to the Wiki Page of our project!

### Which need are we addressing?
The pandemic outbreak of the coronavirus disease COVID-19, caused by the virus species SARS-CoV2, has created unprecedented attention towards the genetic mechanisms of viruses. The sudden outbreak has also shown that the research community is generally unprepared to face pandemic crises in a number of aspects, including well-organized databases and search systems. We respond to such urgent need by means of a novel repository and search system collecting virus sequences and their properties, so as to facilitate current and future research studies.

### What is our background?
Thanks to our previous knowledge in human genomics (documented with our
[conceptual model focused on human genomics](https://doi.org/10.1007/978-3-319-69904-2_26), 
[pipeline for genomic data integration](https://ieeexplore.ieee.org/document/9104916), 
and database for genomic sequences, searchable through the [GenoSurf Web Interface](https://doi.org/10.1093/database/baz132)),
we have been able to rapidly design corresponding systems for the domain of viral genomics.

In April 2020, we proposed the [Viral Conceptual Model (VCM)](https://doi.org/10.1007/978-3-030-62522-1_29), 
which was developed by interviewing a variety of experts of the various aspects of virus research 
(including clinicians, epidemiologists, drug and vaccine developers). 
In August 2020, we produced the corresponding curated database [ViruSurf](https://doi.org/10.1093/nar/gkaa846) [http://gmql.eu/virusurf/](http://gmql.eu/virusurf/), which integrates viral sequences from NCBI GenBank, RefSeq, COG-UK, NMDC and has a special endpoint for data deposited into GISAID [http://gmql.eu/virusurf_gisaid/](http://geco.deib.polimi.it/virusurf_gisaid/).
In Spring 2021, we are proposing EpiSurf [http://gmql.eu/episurf/](http://gmql.eu/episurf/), 
an instrument that supports user-friendly testing of epitope
conservancy within selected populations of interest,
which can be of uttermost relevance for designing
vaccines, drugs, or serological assays.




### How does the interface work?

The web interface of EpiSurf is composed of 4 sections, numbered in the figure below.

1. the menu bar, for accessing services, documentation, and predefined example queries; 
2. [the search interface over sequence metadata attributes](Sequence-population-search); 
3. [the search interface over epitopes](Epitope-search), available in three modes:
      *  [user-defined epitopes](Custom-epitopes)
      *  [IEDB epitopes **without** the calculation of statistics on variants](Epitopes-without-count)
      *  [IEDB epitopes **with** the calculation of statistics on variants](Epitopes-with-count)
4. the results section, showing epitopes with their metadata, counters, and visualization options, which depend on the mode selected above

<p align="center">
<img src="images/screen_example.png" width="550">
</p>

Users should select exactly 
one host organism and 
one virus (pre-selected options are "homo sapiens" and "SARS-CoV-2"), as this is the default configuration for matching sequences with epitopes.
Interaction over (2) and (3) is carefully designed in the three modes, as the underlying system 
builds complex queries that intersect the sequences resulting from (2) with the epitopes resulting from (3) by considering the amino acid changes exhibited by sequences within given epitope ranges.




### What is our novelty?
By means of complex search queries over our database it is possible to help virus research, according to the requirements provided by several domain experts (see the 'Acknowledgements' page); this is not currently supported by existing systems, which typically offer very nice visual interfaces reporting results of data analysis but limited search capabilities. 
See [Example queries](Example-queries) page to see both simple examples and more advanced examples inspired by recent research works.



