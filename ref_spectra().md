[ref_spectra()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/ref_spectra.m)

This function provides options for referencing NMR spectra (e.g. to DSS or another chemical shift standard peak). Required 'spectra' structure data. 

NOTE: since a consensus ppm vector must be chosen and tiny differences in digitization occur, ppm vector values before and after referencing will not match exactly for some spectra. We have not found this to be problematic in our analyses. 

Graphical representation?

Known bugs:
none known

Typical next steps:
re-running ([Setup1D()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Setup1D())), [Remove ends](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/remove_ends()), [Remove regions](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/remove_region())

Tags: [1D Processing](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/1D-Processing)
