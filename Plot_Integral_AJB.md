[Plot_Integral_AJB](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/msystems_ridA_functions/Plot_Integral_AJB.m)

Description: This function is automatically called by the 'integrate' function Generates a series of matlab figures showing plots for all designated spectral peaks for
all samples used when calling the 'integrate' function. Figures are seperated according to whether they show wild-type sample data or mutant
sample data. Each spectral peak's figure data is placed in a directory labeled according to the ppm value of the peak within a master
'Integrals' Directory generated in the current directory used when calling the function. 
Plots show a blue line outlining the spectral peak area used for integration of the whole peak (TA) and a red line depicting the baseline integrated and subtracted from the total peak integration value (BA), generating a Peak
integral value (PA) for each sample. This function and the corresponding 'integrate' function only work for pairwise peak integration comparisons

Graphical Representation: 

Known bugs: nan

Typical next steps: [Univariate-statistics](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Univariate-statistics), [Multivariate-Statistics](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Multivariate-Statistics)

Tags: [Feature-Selection-Extraction](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Feature-Selection-Extraction), [Univariate-Statistics](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Univariate-Statistics), [integrate](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/integrate), [Feature-Selection-Extraction](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Feature-Selection-Extraction), [msystems_ridA_functions](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/msystems_ridA_functions)
