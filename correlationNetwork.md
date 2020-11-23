[correlationNetwork](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/correlationNetwork.m)

Generates an edge table file with all pairwise correlations between peaks (STOCSY relationships) in a spectral matrix. This file can be directly imported into Cytoscape for network visualization of clusters of peaks, which can indicate intramolecular relationships. 
Intended for use on features rather than full-res data. Includes hard thresholds for correlation.

Known bugs: Category columns are still in development. Duplicate edge removal needs work.

Typical next steps: Visualization in Cytoscape (see guide here: https://www.dropbox.com/s/dwmyy1hpvyfym12/Cytoscape%20How-to%20for%20correlation%20%28STOCSY%29%20networks.docx?dl=0)

Tags: [1D Processing](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/1D-Processing) 

References: For a similar approach, see: https://www.frontiersin.org/articles/10.3389/fpls.2018.01155/full. 
