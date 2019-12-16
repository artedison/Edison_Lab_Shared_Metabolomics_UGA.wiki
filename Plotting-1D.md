The toolbox provides several options for plotting 1D NMR spectra. 

The most common way to plot is to use Matlab's plotr function, which reverses the x-axis (common for NMR spectra):
    figure, plotr(ppmVector, spectralMatrix)

For plotting groups of spectra together by color:
    plot_spec()

To put several plots together in the same figure:
    MultiplePlot()
