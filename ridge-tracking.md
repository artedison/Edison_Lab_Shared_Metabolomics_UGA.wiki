Ridge tracking is the method used in analyzing time series NMR data. Quantifying changing peaks through time is like tracking ridges 

It is implemented by both [clustering](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/HR_MAS/STEP_2_ridge_tracing.m) and [curvature](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/tree/master/metabolomics_toolbox/code/ridge_tracking) techniques. 

The main function on the new curvature based approach is [here](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/ridge_tracking/ridgetracing_newmeth/ridgetrace_power2_ext.m). For more information, please refer to [readme](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/ridge_tracking/README.md) and [tutorial](https://www.dropbox.com/s/is9w5hrpkj6vv6r/Supplementary_File_S1_tutorial_final_clean.pdf?dl=0)

Ref:

Wu, Y., Judge, M. T., Arnold, J., Bhandarkar, S. M. & Edison, A. S. RTExtract: Time-series NMR spectra quantification based on 3D surface ridge tracking. Bioinformatics, doi:10.1093/bioinformatics/btaa631 (2020).

