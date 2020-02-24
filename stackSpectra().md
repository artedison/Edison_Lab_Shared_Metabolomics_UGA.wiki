[stackSpectra()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/c323709bfee578217aea42563df3d5426993ef57/metabolomics_toolbox/code/HR_MAS/stackSpectra.m)

stackSpectra(matrix,currentppm,horzshift,vertshift,plotTitle)

This function plots spectra sequentially so that trends can be seen for peaks across samples instead of simply overlaying them. The plot is functionally like plot(), but uses area() instead so that the area under each spectrum blocks what lies behind it. This is critical for interpretability. Exporting this in a vectorized way, however, takes forever if possible at all.

Graphical representation: NA

Known bugs: NA

Typical next steps:
look at the stack spectra plot

Tags:
[1D Processing](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/1D-Processing), [general plotting](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/General-Plotting)

References:
