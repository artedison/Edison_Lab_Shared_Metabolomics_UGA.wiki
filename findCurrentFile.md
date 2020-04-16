[findCurrentFile](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/blob/c49b9f430599a5fcf1440196aeac25adc612d9b5/metabolomics_toolbox/code/findCurrentFile.m)

Finds and returns the local parent directory (one up from  file location), file location, and filename for the workflow being run  within the MATLAB editor. Intended use is for building directory tree  structures of local filepaths at the beginning of a workflow run to avoid  dependence on manual input for adding files to path and navigation.

No graphical representation

Known bugs: none

Typical next steps: Store directory locations for the workflow, add the project directory to the MATLAB path

Tags: see [Importing Data](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/Importing-Data) and [1D-Processing](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki/1D-Processing)

References: 
modified from: https://www.mathworks.com/matlabcentral/answers/81148-get-path-from-running-script#answer_395208
related: matlab.desktop.editor.getAll from https://www.mathworks.com/matlabcentral/answers/119438-how-can-i-create-a-list-of-m-files-currently-open-in-the-editor#answer_126434
