[**EpiSurf**](http://gmql.eu/episurf/)is a Web application for selecting viral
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


### What is the schema of our database?
The database schema is partially
inherited from [ViruSurf](https://doi.org/10.1093/nar/gkaa846). It contains a central table
describing the SEQUENCE, featuring several characterizing
attributes, and described by four perspectives, marked in the
figure with different colors:
1. The Biological perspective (including the VIRUS and
HOSTSAMPLE tables) is concerned with the virus species
characterization and the host organism, including the
temporal/spatial information regarding the extraction of the
biological sample.
1. The Technological perspective (EXPERIMENTTYPE table)
describes the sequencing method.
1. The Organizational perspective (SEQUENCINGPROJECT
table) describes the project producing each sequence.
1. The Analytical perspective provides annotations for
specific sub-sequences and characterizes the variants in
the nucleotide sequence and in the amino acid sequence.
It includes the ANNOTATION, AMINOACIDVARIANT,
NUCLEOTIDEVARIANT and VARIANTIMPACT tables.

All tables have a numerical sequential primary key (PK),
named _table_id_; we indicate with foreign keys (FK)
the relationships from a non-key attribute to a primary key
the attribute of a different table. 
With respect to the previous
database version, we added:

1. The HOSTSPECIES table, a connector between the
HOSTSAMPLE and the EPITOPE tables, representing the
identification of the animal species both involved in the
extraction of biological material to be sequenced and in the
epitope design.
1. The EPITOPE table, describing the epitopes extracted
from IEDB, connected both to HOSTSPECIES and to the
VIRUS table (present in the original ViruSurf schema).
1. The EPITOPEFRAGMENT table, which contains the
segments (identified by the epi fragment id) of non
linear epitopes (each of which is contained within one
comprehensive epitope, identified by epitope id). 

<p align="center">
<img src="images/logical_schema.png" width="700">
</p>


### Which data do we provide? 
Currently, ViruSurf includes sequences from GenBank of SARS-CoV2 and also some SARS-CoV sequences; the pipeline is completed and virus species will be progressively added next. For what concerns SARS-CoV2, we also include sequences from COG-UK. GenBank and COG-UK data are made publicly available and can be freely downloaded and re-distributed. Special arrangements have been agreed with GISAID, resulting in a GISAID-enabled version of ViruSurf, at http://gmql.eu/virusurf_gisaid/. Due to constraints imposed by GISAID, the database exposed in this version lacks the original sequences, certain metadata and nucleotide variants; moreover, GISAID requires their dataset not to be merged with other datasets. Hence, the two versions of ViruSurf should be used separately, and a certain amount of integration effort must be carried out by the user.

### How does the interface work?
The search server interface is composed by 4 sections, described in the following picture:

<p align="center">
<img src="images/screen_example.png" width="550">
</p>


The interface is composed of 4 sections: 
1. [Top bar](Top-bar): a menu bar to access the different services, documentation and query utilities; 
1. [Metadata search](Metadata-search): the search interface over the metadata attributes; 
1. [Variant search](Variant-search): the search interface over annotations and nucleotide/amino acid variant information;
1. [Results visualization](Results-visualization): a result visualization section, showing a flexible table with the resulting sequences, described by their metadata.

Results produced by the search interface (2) are updated at each step to reflect the additional search conditions, and the counts are dynamically displayed to help users in assessing if query results match their intents. The interface enables an interplay between search performed within parts (2) and (3), thereby allowing to build complex queries given as the logical conjunction - of arbitrary length - of filters set in (2) and in (3). The menu bar includes a link to the GISAID-specific ViruSurf search engine. A Wiki-page supports the user by documenting the aspects of search queries; on the top right of the interface we provide various predefined queries.

### What is our novelty?
By means of complex search queries over our database it is possible to help virus research, according to the requirements provided by several domain experts (see the 'Acknowledgements' page); this is not currently supported by existing systems, which typically offer very nice visual interfaces reporting results of data analysis but limited search capabilities. 
See [Example queries](Example-queries) page to see both simple examples and more advanced examples inspired by recent research works.


### Additional Information
If you are interested in our data integration pipeline, which builds the database that feeds ViruSurf, please refer to [ViruSurf Downloader](https://github.com/acanakoglu/virusurf_downloader) project.

Please be aware that the data repository and interface are undergoing continuous improvements and new data ingestion. Therefore the documentation hereby provided may at times provide outdated information, counts or figures. We apologize in advance for such misalignments, which in any case should not compromise the clarity of this introductory guide.

### Website's browser compatibility
| OS Version | Chrome | Firefox | Microsoft Edge | Safari | Opera |
| --- | --- | --- | --- | --- |  --- |
| Linux	CentOS 7 | 74.0.3729.169 | 67.0 | n/a | n/a | not tested |
| MacOS	Mojave | 74.0.3729.169 | 67.0 | n/a | 12.1.1 | 60.0.3255.160 |
| Windows 10 | 74.0.3729.169 | 67.0 | not compatible (up to 18) | n/a | not tested |

Note that IE11 and Safari 9 are supported only with polyfill, while IE9 / IE10 are not supported.



