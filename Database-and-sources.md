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
<img src="images/db.png" width="700">
</p>


### Which data do we provide? 

**Sequence population data**

EpiSurf database is fuelled by the same automatic import pipeline that frequently extracts and processes sequences, metadata, and variant information for populating the [ViruSurf](http://gmql.eu/virusurf/) database.
Specifically, we extract sequences and their metadata from COG-UK and GenBank, whereas we compute amino acid changes according to the following steps.

For each virus species:
* manual selection of a reference sequence and a set of annotations;

For each sequence:
* computation of the optimal global alignment to the reference by means of the Needleman-Wunsch (NW) algorithm;
* identification of the sub-sequences corresponding to the reference annotations;
* translation of coding regions into their equivalent amino acid sequences;
* alignment of translated amino acid sequences to the corresponding reference amino acid sequences (also using NW);
* inference of amino acid changes. 


Currently, EpiSurf includes sequences from GenBank of SARS-CoV2 and also some SARS-CoV sequences; the pipeline is completed and virus species will be progressively added next. For what concerns SARS-CoV2, we also include sequences from COG-UK. GenBank and COG-UK data are made publicly available and can be freely downloaded and re-distributed. 

Special arrangements are being discussed with GISAID, resulting in a GISAID-enabled version of EpiSurf, at [http://gmql.eu/episurf_gisaid/](http://gmql.eu/episurf_gisaid/). Due to constraints imposed by GISAID, the database exposed in this version lacks the original sequences and certain metadata; moreover, GISAID requires their dataset not to be merged with other datasets. Hence, the two versions of ViruSurf should be used separately, and a certain amount of integration effort must be carried out by the user.


**Epitope data**

We regularly download and process experimental epitope sequences and their metadata. The process is controlled by an automated pipeline that retrieves the DB exports of B cell, T cell, and MHC ligand in the form of CSV files from the [IEDB Database Export site](https://www.iedb.org/database_export_v3.php) at the section ''CSV Metric Export''. 
After extraction, each file is parsed as regular tabular data, which allows for easy selection of the relevant characteristics. Indeed, the attributes available in our database are copied _as is_ from the origin, with the exception of attributes regarding assays, which are concatenated in a single epitope in EpiSurf and the response_frequency_pos, which is calculated as an aggregation over all the positive assays that derived the epitope.

We download and process epitope sequences related to SARS-CoV-2 at a predefined interval of one week, while we process epitopes for all the other viral species available through ViruSurf every six months. Of course, the diversity in update rates reflects the importance of having up-to-date data for each virus in the current situation and is subject to change in the future.