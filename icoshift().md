[icoshift()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/c526ecf466d1d111b1240947a88dcd3ab9a71f1e/metabolomics_toolbox/code/base_functions/icoshift.m)

interval Correlation Optimized shifting
Splits a spectral database into "inter" intervals and coshift each vector left-right to get the maximum correlation toward a reference or toward an average spectrum in that interval. Missing parts on the edges after shifting are filled with "closest" value or with "NaNs".

Graphical representation?

Known bugs:
Not known.

Typical next steps: [normalization](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Normalization)

Tags: [alignment](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Alignment) [star_align1D()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/star_align1D()) [guide_align1D()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/guide_align1D())

References:

Savorani F., Tomasi G., Engelsen S.B. icoshift: A versatile tool for the rapid alignment of 1D NMR spectra. J. Magn. Reson. 2010;202:190–202. doi: 10.1016/j.jmr.2009.11.012.