This is an example analysis pipeline for skin conductance (SC) data collected using Biopac. It is based on [this script](https://github.com/gabenespoli/physiohearingaids/blob/master/analysis/ec_phz_create_loop.m) and [this script](https://github.com/gabenespoli/physiohearingaids/blob/master/analysis/ec_phz_create.m), which loop through a specified set of Biopac AcqKnowledge files, import them into PHZLAB, perform some preprocessing and epoching, and save them as PHZ files (.phz).

## 1. Convert Biopac AcqKnowledge Files to MATLAB Files

The first step with Biopac data is to convert your AcqKnowledge (.acq) files into MATLAB (.mat) files. This can be done from AcqKnowedge by using the 'File > Save as...' menu. Save these MATLAB files in a logical place, you're going to need the filepath for your script.

## 2. Loading and Processing a Single File



```matlab
fname = 'path/to/filename/1-1.mat';
PHZ = phz_create('file',        fname, ...
                 'filetype',    'acq', ...
                 'channel',     4, ...
                 'namestr',     'participant-session');
```








