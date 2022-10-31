
The web interface of EpiViruSurf is composed of 4 sections, numbered in the figure below with BLACK FRAMES.

1. the menu bar, for accessing services, documentation, and predefined example queries; 
2. [the search interface over sequence metadata attributes](Sequence-population-search); 
3. [the search interface over epitopes](Epitope-search), available in three modes (numbered with GREEN FRAMES):
      1.  [user-defined epitopes](Custom-epitopes)
      1.  [IEDB epitopes **without** the calculation of statistics on variants](Epitopes-without-count)
      1.  [IEDB epitopes **with** the calculation of statistics on variants](Epitopes-with-count)
4. the results section, showing epitopes with their metadata, counters, and visualization options, which depend on the mode selected above. In the figure, we show three parts of the table (with BLUE FRAMES), one for opening IEDB or VirusViz links, one for metadata, and one for statistics and quantitative tools.

<p align="center">
<img src="images/fig2.jpg" width="800">
</p>

Users should select exactly 
one host organism and 
one virus (pre-selected options are "homo sapiens" and "SARS-CoV-2"), as this is the default configuration for matching sequences with epitopes.
Interaction over (2) and (3) is carefully designed in the three modes, as the underlying system 
builds complex queries that intersect the sequences resulting from (2) with the epitopes resulting from (3) by considering the amino acid changes exhibited by sequences within given epitope ranges.

