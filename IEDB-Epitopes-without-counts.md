`Mode 2` (and also [Mode 3](IEDB-Epitopes-with-counts)) takes advantage of the epitopes publicly deposited to IEDB. 
The user can select epitopes by using seven different drop-down menus, representing metadata attributes of epitopes, extracted from IEDB: 
* the protein, 
* the type of experiment performed to predict the epitope, 
* the presence of specific HLA restrictions, 
* if it is linear or discontinuous, 
* the allowed range of response frequency,
* a range of coordinates (i.e., all epitopes overlapping with the coordinate range are selected), 
* the specific epitope identifier within IEDB.

The selection condition is determined as a conjunction of the filters selected in each drop-down menu; the protein and position range accept a single value as a filter, the other attributes accommodate multiple values (intended in disjunction).

Results in the bottom panel are in a tabular format; each row of the table represents one epitope, with links that refer it back to IEDB pages and relevant metadata (columns can be sorted and selected/deselected); the full table can be downloaded as a CSV file. 
VirusViz may be invoked on: 
1. the full population of sequences and all epitopes in the results (using the button at the top of the table); 
1. the full population of sequences and one specific epitope (using the button on the epitope's row). 
In both cases, users should invoke the visualizer after selecting populations of small size.