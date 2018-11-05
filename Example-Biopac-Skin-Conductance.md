This is an example analysis pipeline for skin conductance (SC) data collected using Biopac, and is based on [this script](https://github.com/gabenespoli/physiohearingaids/blob/master/analysis/ec_phz_create.m). It concerns loading a single Biopac file into PHZLAB, doing some preprocessing, and saving or returning the resultant PHZ variable. This tutorial is presented with looping in mind, and is intended to work together with the [[looping example|Example-Looping-Files]].


## 1. Organize your files

### Convert Biopac AcqKnowledge files to MATLAB files

The first step with Biopac data is to convert your AcqKnowledge (.acq) files into MATLAB (.mat) files. This can be done from AcqKnowedge by using the 'File > Save as...' menu. Save these MATLAB files in a logical place, you're going to need the filepath for your script.

```matlab
% on my Mac, data files are in the folder /Users/myname/Documents/mystudy/data
rawDataFolder = fullfile('~', 'Documents', 'mystudy', 'data');
```

### Naming convention for filenames

Make sure that your files are consistently named. Ideally, any grouping variable labels for each file should be in the filename. PHZLAB is able to read these values automatically so that they don't have to be entered manually (or with a custom script) for each file. We're going to use the `namestr` option to tell PHZLAB where in the filename each grouping variable label is. For example, if your filename is 'mystudy-1-control-2.mat', which represents the participant number (1), group (control), and session (2), we can use the following value for the `namestr` variable:

```matlab
namestr = 'mystudy-participant-group-session';
```

Note that the filenames cannot contain the words 'participant', 'group', 'condition', 'session', or 'trials' for this to work, and each label must be separated on both sides by some kind of delimiter. A hyphen (-) or an underscore (\_) are good choices.

### Channel

If your Biopac file has multiple channels of data, make sure you know on which channel your desired data were recorded. PHZLAB will prompt you for this information if you leave it out, but we want to automate things as much as possible.

```matlab
channelNumber = 4;
```

## 2. Load a single data file into PHZLAB

The only thing missing is the name of the specific file we want to load. (Note that when we drop all this code into a script in order to loop it, we're going to have to turn this into an input argument somehow. [[The looping tutorial|Example-Looping-Files]] talks about options for doing this.)

```matlab
fname = fullfile(rawDataFolder, 'mystudy-1-control-2.mat');
```

Now we can build a call to `phz_create` to load our data file. 

```matlab
PHZ = phz_create('file',        fname, ...
                 'namestr',     namestr, ...
                 'channel',     channelNumber, ...
                 'filetype',    'acq');
```

Setting the `'filetype'` to `'acq'` tells PHZLAB that this MATLAB file was saved from AcqKnowledge. This means that this MATLAB file contains other information like sampling rate, data type, and units are present, and PHZLAB will automatically copy this information to the PHZ struct. Additionally, it will infer the `PHZ.times` field based on the sampling rate and the size of the data matrix.

## 3. Do some preprocessing








