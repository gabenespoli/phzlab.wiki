This is an example analysis pipeline for skin conductance (SC) data collected using Biopac, and is based on [this script](https://github.com/gabenespoli/physiohearingaids/blob/master/analysis/ec_phz_create.m). It concerns loading a single Biopac file into PHZLAB, doing some preprocessing, and saving or returning the resultant PHZ variable. This tutorial is presented with looping in mind, and is intended to work together with the [[looping example|Example-Looping-Files]].

## 1. Organize your files

### Convert Biopac AcqKnowledge files to MATLAB files

The first step with Biopac data is to convert your AcqKnowledge (.acq) files into MATLAB (.mat) files. This can be done from AcqKnowedge by using the 'File > Save as...' menu. Save these MATLAB files in a logical place, you're going to need the filepath for your script.

```matlab
% on my Mac, raw data files are in the folder /Users/myname/Documents/mystudy/data/raw
rawDataFolder = fullfile('~', 'Documents', 'mystudy', 'data', 'raw');
```

### Naming convention for filenames

Make sure that your files are consistently named. Ideally, any grouping variable labels for each file should be in the filename. PHZLAB is able to read these values automatically so that they don't have to be entered manually (or with a custom script) for each file. We're going to use the `namestr` option to tell PHZLAB where in the filename each grouping variable label is. For example, if your filename is 'mystudy-1-control-2.mat', which represents the participant number (1), group (control), and session (2), we can use the following value for the `namestr` variable:

```matlab
namestr = 'mystudy-participant-group-session';
```

Note that for this to work, the filenames cannot contain the words 'participant', 'group', 'condition', 'session', or 'trials', and each label must be separated on both sides by some kind of delimiter. A hyphen (-) or an underscore (\_) are good choices.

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

Setting the `'filetype'` to `'acq'` tells PHZLAB that this MATLAB file was saved from AcqKnowledge. This means that this MATLAB file contains other information like sampling rate, data type, and units are present, and PHZLAB will automatically copy this information to the PHZ struct. Additionally, it will infer the `PHZ.times` field based on the sampling rate and the size of the data matrix. There are many other options for `phz_create` that can be found in the [documentation](https://github.com/gabenespoli/phzlab/blob/master/phz_create.m).

## 3. Do some preprocessing

### 3-1 Filtering

If you are going to filter your data then it is usually a good idea to do it first. Once the data are epoched and if the epochs are relatively short, filtering will distort the beginning and end of each trial (edge effects).

```matlab
% apply a 1 Hz high-pass filter
PHZ = phz_filter(PHZ, [1 0 0]);
```

### 3-2 Epoching

Epoching is the process of splitting continuous data into separate epochs, or trials. PHZLAB requires that a) your trials are all the same length, and b) know the time of each trial. Finding these times is a process all its own, and PHZLAB has some functions that can help with this. See the [[Finding Epoch Times|Finding-Epoch-Times]] tutorial.

```matlab
% get epoch times with custom function
times = getEpochTimes(fname); % times are returned in seconds

% epoch spans from 1 second prior to 7 seconds after the epoch time
extractWindow = [-1 7];

% split data into epochs
PHZ = phz_epoch(PHZ, times, extractWindow);
```

### 3-3 Get Trial Labels

Now that the data are split into trials, we will likely want to label each trial according to the stimulus that was played. PHZLAB expects that these labels are a vector, cell array, or categorical array. Obtaining these labels is out of the scope of PHZLAB. The `phz_labels` function will make sure the labels fit the number of trials before adding them, and will update `PHZ.history`.

```matlab
% get trial labels with custom function
labels = getTrialLabels(fname);
PHZ = phz_labels(PHZ, labels);
```

### 3-4 Set Time Regions of Interest

It can be handy to specify some time regions of interest directly in the PHZ struct. By specifying these windows in `PHZ.region`, we can use the strings `'baseline'` and '`target`' when interacting with PHZLAB, instead of specifying the exact window every time. In our SC example, the trials may have been structured so that there is a 1-second baseline period before stimulus onset and the stimulus extends for 4 seconds. We also know that SC responses tend to lag by about 2 seconds, so we would like to start our analysis window 2 seconds late.

```matlab
PHZ.region.baseline = [-1 0];
PHZ.region.target = [2 6];
```

### 3-5 Add Presets

This is where PHZLAB really shines. By adding plot and table presets, it is easy to apply, compare, and modify different processing pipelines. Please see the [[presets|Presets]] tutorial for more details. Note that there are more efficient ways to write the code below.

```matlab
PHZ.lib.plots.myplot.reject = 10;
PHZ.lib.plots.myplot.blsub = 'baseline';
PHZ.lib.plots.myplot.region = 'target';
PHZ.lib.plots.myplot.feature = 'mean';
PHZ.lib.plots.myplot.sigstar = 'unpaired';
PHZ.lib.plots.myplot.fontsize = 18;
PHZ.lib.plots.myplot.pretty = true;
PHZ.lib.plots.myplot.save = true;

PHZ.lib.tables.mytable.reject = 10;
PHZ.lib.tables.mytable.blsub = 'baseline';
PHZ.lib.tables.mytable.region = 'target';
PHZ.lib.tables.mytable.feature = 'mean';
PHZ.lib.tables.mytable.filename = 'mytable.csv';
PHZ.lib.tables.mytable.save = true;
```

### 3-6 Save the PHZ struct

This is a good time to save the PHZ struct as a .phz file.

```matlab
% folder to put phzfiles (make sure this folder exists first)
phzFilesFolder = fullfile('~', 'Documents', 'mystudy', 'data', 'phzfiles');

% use the same filename as the raw data, but .phz instead
[pathstr, name, ~] = fileparts(fname);
savename = fullfile(pathstr, [name, '.phz']);

% save the file
PHZ = phz_save(PHZ, savename);
```

If you want to come back and look at this particular file later, use `phz_load` to open it again.

```matlab
PHZ = phz_load('my_first_phz_file.phz');
```

From here, many PHZLAB files can be combined into a single one, allowing you to make plots and tables of the entire dataset together. This is discussed in the [[looping|Example-Looping-Files]] tutorial.
