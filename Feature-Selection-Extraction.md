Spectra can be broken up into constituent features, which give us information about underlying signals. In NMR data, a signal gives rise to a Lorentzian 'peak' about a particular frequency. We call these peaks 'features', as they represent distinct, though often connected, pieces of information about the constituent signals in a spectrum. 

We use various scripts to assist with quantification:

The maximum intensity of a peak is a convenient approximation for the signal intensity:

PeakPick1D()

Statistical Recoupling of Variables (SRV). Ref. Blaise, B. et al (2009) Statistical recoupling prior to significance testing in nuclear magnetic resonance based metabonomics, Anal. Chem., 81(15), 6242-6251.

More robust quantification requires integration of peaks, as peak shape with width can change. Determining the boundaries of peaks is a difficult task. We utilize several tools for this:

our Manual Binning Workflow (defining rectangular bucket boundaries with the mouse)

automated bucketing using opt_bucket() (from Laboratory for Theoretical and Applied Chemometrics Institute of Chemistry - University of Campinas) Ref: SAA Sousa, A Magalhães, MMC Ferreira, Optimized Bucketing for NMR spectra: Three case studies. Chemometrics and Intelligent Laboratory Systems, 122, 93-102 (2013).

For 2D, see segment2D and 2D quantification

For CIVM data, we utilize an approach called ridge tracing/ridge tracking:


2D 

[bin2D()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/bin2D())

[IntegralPeak_roi()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/IntegralPeak_roi())