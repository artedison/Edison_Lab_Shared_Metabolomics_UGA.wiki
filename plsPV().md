[plsPV()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/530a1a828f2a5a3103f671d9241df6220ddc1ca3/metabolomics_toolbox/code/base_functions/plsPV.m)

PLS=plsPV(X,Y,nfold,type,permutations,method)

Calculates a partial least squares regression of Y on X using PLS components of X by SIMPLS algorithm and outputs an array with scores, and loadings for each PLS component and the PLS coefficients vector. This function **uses nfold permutation-validation** to avoid overfitting, and the user will be asked to select the optimal number of PLS components to avoid over- and under-fitting the data.  This function can perform PLS regression or PLS discriminant analysis. Scaling is performed during validation in order to avoid the introduction of bias.


Graphical representation: NA

Known bugs: NA

Typical next steps:
[VisScores](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/530a1a828f2a5a3103f671d9241df6220ddc1ca3/metabolomics_toolbox/code/VisScores.m), [VisLoadings1D](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/c526ecf466d1d111b1240947a88dcd3ab9a71f1e/metabolomics_toolbox/code/base_functions/VisLoadings1Dpeak.m), 

also see related function with n-fold cross-validation: [plsCV()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/5bcd01e6e320ca23d44e812d10b09855d46b287d/metabolomics_toolbox/code/base_functions/plsCV.m)

Tags: [Multivariate Statistics](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Multivariate-Statistics), [Group Separation](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Group-Separation)

References:
