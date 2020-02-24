
[guide_align1D()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/ac3fd36f94a4a84fc90563d4360dae4db95f59fe/metabolomics_toolbox/code/guide_align1D.m)
  
Calculates guided alignment using hierarchical clustering and an alignment method of your choice - default is PAFFT

Graphical representation?

Known bugs:
21JAN2019: FT had a problem with it: Error in SegLength=round(SegLength_range(spectra_distance)). 21JAN2019: MJ also had problems before that with guide_align1D().
25FEB2019: 'ICOSHIFT' does not run correctly.

Typical next steps: [normalization](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Normalization)

Tags: [alignment](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Alignment) [star_align1D()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/star_align1D()) [CCOW](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/CCOW()) PARCCOW [PAFFT](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/PAFFT()) [RAFFT](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/RAFFT()) 

References:

Robinette, Steven L., Ramadan Ajredini, Hasan Rasheed, Abdulrahman Zeinomar, Frank C. Schroeder, Aaron T. Dossey, and Arthur S. Edison. 2011. “Hierarchical Alignment and Full Resolution Pattern Recognition of 2D Nmr Spectra: Application to Nematode Chemical Ecology.” Analytical Chemistry 83 (5): 1649–57. https://doi.org/10.1021/ac102724x.