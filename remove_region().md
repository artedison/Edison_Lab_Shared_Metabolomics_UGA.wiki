[remove_region()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/base_functions/remove_region.m)

Remove the empty/noisy regions in the middle of a 1D NMR spectra (typically the solvent signal(s)).
Returns a matrix of edited spectra. Similar to, commutative with [remove_ends()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/remove_ends()), but does not change the ppm vector. Instead fills the removed regions with zeros in the spectra matrix.

Known bugs:

Typical Next Steps: [remove_ends()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/remove_ends())

Tags: [1D-Processing](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/1D-Processing)