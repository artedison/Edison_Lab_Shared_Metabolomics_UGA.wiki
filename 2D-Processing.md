Getting 2D spectra into Matlab from pre-processed data files (usually from NMRPipe?), then running basic processing and visualization steps:

Load the 2D data into Matlab: [Load2D](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Load2D)

Visualize the 2D data before conversion:
[vis2D](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/vis2D)

If spectra need to be referenced/calibrated:
[ref_spectra2D](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/ref_spectra2D)

Convert to a matrix, unify the ppm vectors (interpolates data; this takes a while):
[Setup2D](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Setup2D)

Visualization (after conversion to matrix):
[stackplot](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/stackplot)

Pre-alignment segmentation (optional): [segment2D](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/segment2D)

2D Alignment: [HATS](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/HATS), [star_align2D](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/66c5e5ad8077ad49eabb36d83d9873c3f85584b0/metabolomics_toolbox/code/base_functions/star_align2D.m)

Ref: [basic 2D processing workflow from Steve Robinette](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/preprocess2d.m)

