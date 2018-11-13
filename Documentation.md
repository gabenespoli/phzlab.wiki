Below is a complete list of functions that are included in PHZLAB, along with a
short description of what it does. Documentation for each function is provided
at the top of each file, and can be accessed using the links below. It can also
be obtained from the MATLAB command window using the `help` command:

```matlab
>> help phz_create
```

## File I/O

These functions are used to create, save, load, and generally manage PHZ files.

- [`phz_create`](https://github.com/gabenespoli/phzlab/blob/master/phz_create.m): Create a PHZ structure from a data file.
- `phz_combine`: Combine many PHZ structures into a single one.
- `phz_save`: Save a PHZ structure.
- `phz_load`: Load a PHZ structure.
- `phz_field`: Change the values of certain PHZ structure fields.

## Processing and Analysis

These functions perform some kind of processing to the data in the PHZ
variable. The all add a field to `PHZ.proc`.

- `phz_filter`: Butterworth filtering (requires Signal Processing Toolbox).
- `phz_epoch`: Split a single channel of data into trials.
- `phz_labels`: Add names to each trial of epoched data.
- `phz_rectify`: Full- or half-wave rectification.
- `phz_smooth`: Sliding window averaging (incl. RMS)
- `phz_transform`: Transform data (e.g., square root, etc.)
- `phz_reject`: Mark trials with values exceeding a threshold or SD.
- `phz_blsub`: Subtract mean of baseline region from each trial.
- `phz_norm`: Normalize across specified grouping variables.
- `phz_discard`: Remove trials marked by reject, subset, and review.
- `phz_proc`: Apply many processing functions in one step.
- `phz_subset`: Mark data only from specified grouping variables.
- `phz_region`: Keep only data from a certain time region.
- `phz_feature`: Convert data to the specified feature.
- `phz_summary`: Average across grouping variables.

## Visualization and Export

These functions are used plot data in various ways, and to export data frames
as csv files.

- `phz_review`: Inspect individual trials.
- `phz_plot`: Visualize data as line or bar graphs.
- `phz_writetable`: Export features as a CSV file (e.g., for R).

## Specialty Functions

These functions are provided as utilities to help with tasks not directly
related to PHZLAB per se.

- `phzABR_equalizeTrials`: Equalize the number of trials of each polarity.
- `phzABR_summary`: Add or subtract polarities.
- `phzABR_plot`: Summary plot for ABR data.
- `phz_BTexport`: Export data to [Brainstem Toolbox](http://www.brainvolts.northwestern.edu/).
- `phzBiopac_transform`: Convert data by gain and desired units.
- `phzBiopac_readJournalMarkers`: Read marker times from Biopac AcqKnowledge journal text.
- `phzUtil_findAudioMarkers`: Search for audio onsets in a signal.
