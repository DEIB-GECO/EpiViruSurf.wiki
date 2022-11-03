### What is the schema of our database?

The full documentation of our database schemas (produced with [SchemaSpy](http://schemaspy.org/)) is available:
* for EpiViruSurf, at [http://geco.deib.polimi.it/epivirusurf_schema/](http://geco.deib.polimi.it/epivirusurf_schema/)
* for EpiViruSurf-GISAID, at [http://geco.deib.polimi.it/epivirusurf_gisaid_schema/](http://geco.deib.polimi.it/epivirusurf_gisaid_schema/) 

The database schema is partially
inherited from [ViruSurf](https://doi.org/10.1093/nar/gkaa846). 
It contains a central table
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
Attributes _iedb_epitope_id_ and _epitope_iri_  identify the single epitope within the IEDB system and allow to resort to their information, whereas _external_link_ references the publication where the epitope was first reported (and manually collected by IEDB curation team).
Attributes _virus_id_ and _host_id_ allow linking to the metadata tables that characterize the single epitope for a single host organism and virus, while _protein_name_ indirectly references _product_s of the ANNOTATION table, on which the epitope is located.
We describe the epitope sequence and its connection to the reference sequence of the virus:
the _epitope_sequence_ is the amino acid sequence of the epitope, starting at position _epi_annotation_start_ and finishing at position
_epi_annotation_stop_ of the reference sequence of a given protein referred as _protein_name_;
the _is_linear_ attribute defines continuous (true) or discontinuous (false) epitopes, composed of amino acid residues that may be located on different protein regions -- brought together by protein folding.
Finally, we report information on the experiments performed to retrieve the epitope. 
Each epitope record in EpiViruSurf may correspond to multiple records from IEDB (each assigned to one single experiment, i.e., assay). Therefore the following four fields can take multiple values:
    *  _assay_ indicates the target of the experiment (allowing values ['T cell', 'B cell', 'MHC ligand']);
    * _assay_type_ indicates the outcome -- considering possibly multiple experiments (we have 'positive', 'negative', and 'both', when positive and negative outcomes were included);
    * _hla_restriction_ (also referred to as 'mhc class')  indicates the list of the class (e.g., 'HLA Class I'), or lists of alleles (e.g., 'HLA-B*35:01, HLA-B*15:01') to which the epitope is restricted---this is relevant only for T-cell and MHC Ligand assays; 
    * _mhc_class_ indicates the general classes of alleles provided in the previous field (possible values are 'I', 'II', or 'I,II' if both class I and II alleles are considered).
Finally, we add the _response_frequency_pos_: on IEDB this measure is 
defined as the number of positively responded subjects (R) divided by the total number of those tested (N), summed up by mapped epitopes;
however, to compensate for epitopes that are identified by a low number of assays, we employ a corrected formula (proposed in [Carrasco et al., 2015](https://doi.org/10.1155/2015/763461)) resulting as (R-sqrt(R))/N,
where the importance of corrections decreases as the number of assays increases.
1. The EPITOPEFRAGMENT table, which contains the
segments (identified by the _epi_fragment_id_) of non
linear epitopes (each of which is contained within one
comprehensive epitope, identified by _epitope_id_). 
In the case of linear epitopes, we store a unique fragment in this table. 
The _epi\_fragment\_sequence_ contains the amino acid sequence of the single fragment starting at _epi\_frag\_annotation\_start_ and finishing at _epi\_frag\_annotation\_stop_.

<p align="center">
<img src="images/db.png" width="700">
</p>


### Which data do we provide? 

**Sequence population data**

EpiViruSurf database is fuelled by the same automatic import pipeline that frequently extracts and processes sequences, metadata, and variant information for populating the [ViruSurf](http://gmql.eu/virusurf/) database.
Specifically, we extract sequences and their metadata from COG-UK and GenBank, whereas we compute amino acid changes according to the following steps.

For each virus species:
* manual selection of a reference sequence and a set of annotations;

For each sequence:
* computation of the optimal global alignment to the reference by means of the Needleman-Wunsch (NW) algorithm;
* identification of the sub-sequences corresponding to the reference annotations;
* translation of coding regions into their equivalent amino acid sequences;
* alignment of translated amino acid sequences to the corresponding reference amino acid sequences (also using NW);
* inference of amino acid changes. 


Currently, EpiViruSurf includes sequences from GenBank of SARS-CoV2 and also some SARS-CoV sequences; the pipeline is completed and virus species will be progressively added next. For what concerns SARS-CoV2, we also include sequences from COG-UK. GenBank and COG-UK data are made publicly available and can be freely downloaded and re-distributed. 

Special arrangements have been discussed with GISAID, resulting in a GISAID-enabled version of EpiViruSurf, at [http://gmql.eu/epivirusurf_gisaid/](http://gmql.eu/epivirusurf_gisaid/). Due to constraints imposed by GISAID, the database exposed in this version lacks the original sequences and certain metadata; moreover, GISAID requires their dataset not to be merged with other datasets. Hence, the two versions of ViruSurf should be used separately, and a certain amount of integration effort must be carried out by the user.


**Epitope data**

We regularly download and process experimental epitope sequences and their metadata. The process is controlled by an automated pipeline that retrieves the DB exports of B cell, T cell, and MHC ligand in the form of CSV files from the [IEDB Database Export site](https://www.iedb.org/database_export_v3.php) at the section ''CSV Metric Export''. 
After extraction, each file is parsed as regular tabular data, which allows for easy selection of the relevant characteristics. Indeed, the attributes available in our database are copied _as is_ from the origin, with the exception of attributes regarding assays, which are concatenated in a single epitope in EpiViruSurf and the response_frequency_pos, which is calculated as an aggregation over all the positive assays that derived the epitope.

We download and process epitope sequences related to SARS-CoV-2 at a predefined interval of one week, while we process epitopes for all the other viral species available through ViruSurf every six months. Of course, the diversity in update rates reflects the importance of having up-to-date data for each virus in the current situation and is subject to change in the future.