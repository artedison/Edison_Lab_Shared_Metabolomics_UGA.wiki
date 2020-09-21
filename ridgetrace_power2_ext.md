[ridgetrace_power2_ext](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/b1f19e127b11a71e71018a1b800a1d557bb09351/metabolomics_toolbox/code/ridge_tracking/ridgetracing_newmeth/ridgetrace_power2_ext.m)

ridgetrace_power2_ext(mat,ppm,time,region,path,thredseg,maxaddon,varargin)

The main ridge tracking function.  This function uses orthogonal polynomial, H-K sign graph to track peaks in time series spectral. The ridge will be traced mostly on the time direction. the ridge will be refined in small window and by removing end.

Graphical representation: there should be a graph here but it haven't be here

Known bugs: None

Typical next steps: analyze and plotting the tracked peaks. See example in this [script](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/b1f19e127b11a71e71018a1b800a1d557bb09351/metabolomics_toolbox/code/ridge_tracking/ridgetracing_paper_workflow/repeat.experimental.tracing.pre.m). E.g. [stackSpectra_paintRidges_3return](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/stackSpectra_paintRidges_3return)

Tags: [ridge tracking](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/ridge-tracking)

References:

Wu, Y., Judge, M. T., Arnold, J., Bhandarkar, S. M. & Edison, A. S. RTExtract: Time-series NMR spectra quantification based on 3D surface ridge tracking. Bioinformatics, doi:10.1093/bioinformatics/btaa631 (2020).
