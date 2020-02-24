[normcheck()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/base_functions/normcheck.m)

This function is used to check if all the samples in a dataset need to be or have already been normalized. It displays a histogram and box plots of log-fold change vs. median for all features in each spectrum.  Dilution/ normalization effects are often visible as distributions not centered at 0.

Graphical representation?

Known bugs:

Typical next steps: [normalize()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/base_functions/normalize.m) (if needed).
After normalization, you can do [univariate-statistics](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Univariate-Statistics) or [scale](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Scaling) spectra for multiviariate analyses

Tags:[1D-Processing](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/1D-Processing), [Normalization](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Normalization)

References:
