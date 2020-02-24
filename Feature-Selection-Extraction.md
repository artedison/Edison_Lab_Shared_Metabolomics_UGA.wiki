Spectra can be broken up into constituent features, which allow us to discern distinct information about underlying signals. In NMR data, a signal gives rise to a Lorentzian 'peak' about a particular frequency. As the intensity of a signal from a molecule being observed is directly related to the total mass in the detection volume (i.e. concentration), quantification of a molecule relies on quantifying the signals it produces. 'Features' are distinct pieces of information (such as peaks) in a spectrum. 

The process of quantifying signals in complex spectra presents two complicated problems:
1) Distinguishing features from noise

We use various scripts to assist with quantification:

The maximum intensity of a peak is a convenient approximation for the signal intensity:

PeakPick1D()

Statistical Recoupling of Variables (SRV). Ref. Blaise, B. et al (2009) Statistical recoupling prior to significance testing in nuclear magnetic resonance based metabonomics, Anal. Chem., 81(15), 6242-6251.

More accurate quantification requires integration of peaks. Determining the boundaries of peaks is a difficult task, and we utilize several tools for this:

our Manual Binning Workflow (defining rectangular bucket boundaries with the mouse)

automated bucketing using opt_bucket() (from Laboratory for Theoretical and Applied Chemometrics Institute of Chemistry - University of Campinas) Ref: SAA Sousa, A Magalhães, MMC Ferreira, Optimized Bucketing for NMR spectra: Three case studies. Chemometrics and Intelligent Laboratory Systems, 122, 93-102 (2013).

For 2D, see segment2D and 2D quantification

For CIVM data, we utilize an approach called ridge tracing/ridge tracking:



2D 

[bin2D()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/bin2D())

[IntegralPeak_roi()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/IntegralPeak_roi())