[remove_ends()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/base_functions/remove_ends.m)

Remove the empty/noisy regions on the ends of NMR spectra (typically < -0.5 ppm and > 10 ppm for 1H spectra), stored in a matrix. 

NOTE: ppm vector is altered in this function to reflect the new spectral width. Similar to, commutative with [remove_region()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/remove_region()).

Known bugs:

Typical Next Steps:
[remove_region()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/remove_region())

Tags: [1D Processing](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/1D-Processing), 