[segment2D](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/c526ecf466d1d111b1240947a88dcd3ab9a71f1e/metabolomics_toolbox/code/base_functions/segment2D.m)

Segments 2D NMR spectra into peaks. Produces a mask defining peak boundaries ('label' matrix). 

Graphical representation?

Known bugs: no known bugs, but overlapping ROIs (regions of interest) are not allowed (they are simply overwritten)

Typical next steps: segment2D_2_TopSpin_bounds, fine-tuning in TopSpin, drawing/fine-tuning in rNMR, [HATS](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/HATS)

Tags: [Manual-Bucketing](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Manual-Bucketing), [Feature-Selection-Extraction](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Feature-Selection-Extraction), [2D-Processing](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/2D-Processing), [Alignment](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Alignment)

References:
