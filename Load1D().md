[Load1D()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/master/metabolomics_toolbox/code/Load1D.m)

Loads Bruker NMR data files into Matlab.

Graphical representation? (add image of file paths)

Known bugs:
9JAN2019 filenames read with trailing whitespace. In test toolbox, MC added an extra line to change the character array containing the filenames to a cell array of character vectors, removing the trailing whitespace that was bugging subsequent cellfuns.

Pre-9NOV2018 bugs not included as these were addressed.

Typical next steps:
[Setup1D()](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Setup1D())

Tags: [Importing-Data](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Importing-Data) matlab bruker [1D-Processing](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/1D-Processing)