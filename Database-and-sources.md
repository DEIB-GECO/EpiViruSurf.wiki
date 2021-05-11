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
1. manual selection of a reference sequence and a set of annotations;
For each sequence:
1.  computation of the optimal global alignment to the reference by means of the Needleman-Wunsch (NW) algorithm;
1. identification of the sub-sequences corresponding to the reference annotations;
1. translation of coding regions into their equivalent amino acid sequences;
1. alignment of translated amino acid sequences to the corresponding reference amino acid sequences (also using NW);
1. inference of amino acid changes. 


Currently, EpiSurf includes sequences from GenBank of SARS-CoV2 and also some SARS-CoV sequences; the pipeline is completed and virus species will be progressively added next. For what concerns SARS-CoV2, we also include sequences from COG-UK. GenBank and COG-UK data are made publicly available and can be freely downloaded and re-distributed. 

Special arrangements are being discussed with GISAID, resulting in a GISAID-enabled version of EpiSurf, at http://gmql.eu/e_gisaidpisurf/. Due to constraints imposed by GISAID, the database exposed in this version lacks the original sequences and certain metadata; moreover, GISAID requires their dataset not to be merged with other datasets. Hence, the two versions of ViruSurf should be used separately, and a certain amount of integration effort must be carried out by the user.

**Epitope data**
We import it from IEDB