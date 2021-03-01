The exact locations of NMR peaks can change with various chemical factors and matrix effects, such as changes in pH or metal ion content. As such, peaks don't line up exactly. This complicates the quantification process. Fortunately, several methods exist for aligning the same peaks across different spectra, and we utilize several of these in our toolbox. They can be grouped into three categories of algorithms:


[Star Methods](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/star_align1D)
align to a reference spectrum, and include the following algorithms:
[CCOW](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/CCOW), 
[PAFFT](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/PAFFT), 
[RAFFT](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/RAFFT),
[ICOSHIFT](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/icoshift), and
PARCCOW (parallelized CCOW). 


[HCA-based (HATSPR-like) Methods](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/guide_align1D)
group the spectra by HCA and align the most similar ones first, combining groups as the algorithm proceeds. 
[PAFFT](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/PAFFT), 
[RAFFT](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/RAFFT), 
[ICOSHIFT](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/icoshift), and
[CCOW](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/CCOW). 

[Multi-Align Workflow (combined methods)](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/MultiAlign_workflow)

Additional Refs: 

Vu, Trung Nghia, and Kris Laukens. “Getting Your Peaks in Line: A Review of Alignment Methods for NMR Spectral Data.” Metabolites 3, no. 2 (2013): 259–76. https://doi.org/10.3390/metabo3020259.