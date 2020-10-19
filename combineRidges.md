[combineRidges](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/d1bfe67088b6a67112a19bde150d46dd873c1c46/metabolomics_toolbox/code/HR_MAS/combineRidges.m)

combineRidges(Samples,compoundList,samples,sampleKey)

This function will convert the sample data structure into a compound data structure. Used to simplify the next step (such as plotting). If you are running functions/workflows from HRMAS folder use this function; If you are running functions/workflows in ridge_tracking folder, run [combineRidges_new](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/combineRidges_new)

Graphical representation: NA

Known bugs: NA

Typical next steps: plotting, see [script3](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/241ac0f5239c6fcbae3b17915607f940090f025f/metabolomics_toolbox/code/HR_MAS/STEP_3_combining_ridges.m) and [script4](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/241ac0f5239c6fcbae3b17915607f940090f025f/metabolomics_toolbox/code/HR_MAS/STEP_4_plotting.m)

Tags:

Transformation? [HRMAS](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/HRMAS)

References:

Judge, M. T. et al. Continuous in vivo Metabolism by NMR. Frontiers in Molecular Biosciences 6, doi:10.3389/fmolb.2019.00026 (2019).
