1. Before: 

Install PLS-toolbox, add path of PLS-toolbox, remove path for metabolic toolbox (do the reverse thing after running pls-toolbox)

Installation follows [here](https://www.dropbox.com/work/Resources/Programs_tutorials_scripts/PLS_toolbox_install)

```
currpath=path;
restoredefaultpath;
addpath(genpath("PATH/TO/INSTALLED/PLSTOOLBOX"));
addpath("OTHER/PATH/YOU/NEED");
```

Bin data

Read user guide [here](http://wiki.eigenvector.com/index.php?title=Main_Page)

helpful [video](https://www.dropbox.com/sh/jqg6yqav7l1b6fx/AADMylmxWPZYD__Abrb-Elsea?dl=0)


2. Start: 

```
>>analysis
```

Load data (pre-separate out test set and not load into the pls-toolbox pipeline)

Preprocessing: autoscale

Variable selection: GA (big sample), VIP (small sample)


# Attentions

1. multi-class classification

Using dummy variable is actually possible for multi-class case in PLS-toolbox ([here](https://wiki.eigenvector.com/index.php?title=Plsda) and [here](https://wiki.eigenvector.com/index.php?title=PLSDA_Class_Groups_Interface)). However, the default plotting in PLS-toolbox seems not supporting multi-class coloring (for dummy variable).