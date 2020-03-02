[star_align1D()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/9d483d686c1ff8401f46225f75634be88803fed6/metabolomics_toolbox/code/star_align1D.m)

Calculates star alignment to a representative spectrum using alignment method of your choice - default is PAFFT.
alignment_method: string, either 'CCOW','PARCCOW','ICOSHIFT','RAFFT', or 'PAFFT'

Graphical representation?

Known bugs:
20JAN2019: FT had some problems with star_align1D() and got errors. 
23JAN2019: FT could only use PAFFT and RAFFT with star_align1D().
24JAN2019: SZ had no problem for CCOW, PARCCOW, PAFFT and RAFFT.
25FEB2019: 'ICOSHIFT' does not run correctly.
 
Typical next steps:

look at the spectra

Tags:
[alignment](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Alignment), [CCOW()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/CCOW()), [PARCCOW()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/PARCCOW()), [PAFFT()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/PAFFT()), [RAFFT()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/RAFFT()), [1D processing](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/1D-Processing)

References: