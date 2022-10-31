Welcome to the Wiki Page of EpiViruSurf!

### What is EpiViruSurf?
[**EpiViruSurf**](http://gmql.eu/epivirusurf/) is a Web application for selecting viral
populations of interest and then analyzing how their
amino acid changes are distributed throughout epitopes.

### What data does EpiViruSurf use?
Viral sequences are searched within ViruSurf, which stores curated metadata and amino acid changes imported from the most widely used deposition sources for viral databases ([GenBank](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/), [COG-UK](https://www.cogconsortium.uk/), and [GISAID](https://www.gisaid.org/)).

Epitopes are searched within the open-source [Immune Epitope Database (IEDB)](https://www.iedb.org/) or directly proposed by users by indicating their start and stop positions in the context of a given viral protein.

### What does EpiViruSurf do exactly?
Amino acid changes of selected populations are joined with  epitopes of interest; 
a result table summarizes, for each epitope, statistics about the overlapping amino acid changes and about the sequences carrying such alterations. Results may also be inspected by the [VirusViz](http://gmql.eu/virusviz/) Web application; 
epitope regions are highlighted within the given viral protein, and changes can be comparatively inspected. 
For sequences mutated on the epitope, we also offer a complete view of the amino acid changes distribution, optionally grouped by location, collection date, or lineage.

### What is EpiViruSurf ultimate target?
Thanks to its functionalities, EpiViruSurf supports user-friendly testing of epitope conservancy within selected populations of interest, which can be of uttermost relevance for designing vaccines, drugs, or serological assays.
See [Examples-of-use](Examples-of-use) page to see possible applications.
***

### How is this WIKI organized?

If you need information on our database and data sources, start [here](Database-and-sources)

If you need a rich introduction to the interface, start [here](Interface-introduction)

--->
**If you are impatient... and want a quick introduction with an example, start [here](Quick-walk-through-example)!**
<---

If you wish to see a simple walk-through example and three rich use cases, start [here](Examples-of-use)

You should finally read our [Disclaimer](Disclaimer), [What we support](What-we-support), and the [External software](External-software) 

***


### Who are we and what is our background?
We are a group of Bioinformatics researchers from Politecnico di Milano, led by Prof. Stefano Ceri.
You can see our Data-driven Genomic Computing Project [here](http://bioinformatics.deib.polimi.it/geco/)
The EpiViruSurf project has been led by Dr. Arif Canakoglu and built by the team as indicated [here](http://geco.deib.polimi.it/virusurf/repo_static/about_episurf.html). 

Thanks to our previous knowledge in human genomics (documented with our
[conceptual model focused on human genomics](https://doi.org/10.1007/978-3-319-69904-2_26), 
[pipeline for genomic data integration](https://ieeexplore.ieee.org/document/9104916), 
and database for genomic sequences, searchable through the [GenoSurf Web Interface](https://doi.org/10.1093/database/baz132)),
we have been able to rapidly design corresponding systems for the domain of viral genomics.

In April 2020, we proposed the [Viral Conceptual Model (VCM)](https://doi.org/10.1007/978-3-030-62522-1_29), 
which was developed by interviewing a variety of experts of the various aspects of virus research 
(including clinicians, epidemiologists, drug and vaccine developers). 
In August 2020, we produced the corresponding curated database [ViruSurf](https://doi.org/10.1093/nar/gkaa846) [http://gmql.eu/virusurf/](http://gmql.eu/virusurf/), which integrates viral sequences from NCBI GenBank, RefSeq, COG-UK, NMDC and has a special endpoint for data deposited into GISAID [http://gmql.eu/virusurf_gisaid/](http://geco.deib.polimi.it/virusurf_gisaid/).
In Spring 2021, we are proposing EpiViruSurf [http://gmql.eu/epivirusurf/](http://gmql.eu/epivirusurf/), 
an instrument that supports user-friendly testing of epitope
conservancy within selected populations of interest,
which can be of uttermost relevance for designing
vaccines, drugs, or serological assays.





