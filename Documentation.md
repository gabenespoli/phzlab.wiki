Below is a complete list of user functions that are included in PHZLAB, along
with a short description of what it does. Documentation for each function is
provided at the top of each file, and can be accessed using the links below. It
can also be obtained from the MATLAB command window using the `help` command:

```matlab
>> help phz_create
```

Tutorials on how these functions work together can be found the sidebar menu of
this wiki. Also included are tips on writing custom scripts to automate much of
your analysis. These tutorials together with the below function references
comprise PHZLAB's documentation.

## File I/O

These functions are used to create, save, load, and generally manage PHZ files.

- [`phz_create`](https://github.com/gabenespoli/phzlab/blob/master/phz_create.m): Create a PHZ structure from a data file.
- [`phz_combine`](https://github.com/gabenespoli/phzlab/blob/master/phz_combine.m): Combine many PHZ structures into a single one.
- [`phz_field`](https://github.com/gabenespoli/phzlab/blob/master/phz_field.m): Change the values of certain PHZ structure fields (beta).
- [`phz_load`](https://github.com/gabenespoli/phzlab/blob/master/phz_load.m): Load a PHZ structure.
- [`phz_save`](https://github.com/gabenespoli/phzlab/blob/master/phz_save.m): Save a PHZ structure.

## Processing

These functions perform some kind of processing to the data in the PHZ
variable. The all add a field to `PHZ.proc`.

- [`phz_blsub`](https://github.com/gabenespoli/phzlab/blob/master/phz_blsub.m): Subtract mean of baseline region from each trial.
- [`phz_discard`](https://github.com/gabenespoli/phzlab/blob/master/phz_discard.m): Remove trials marked by reject, subset, and review.
- [`phz_epoch`](https://github.com/gabenespoli/phzlab/blob/master/phz_epoch.m): Split a single channel of data into trials.
- [`phz_filter`](https://github.com/gabenespoli/phzlab/blob/master/phz_filter.m): Butterworth filtering (requires Signal Processing Toolbox).
- [`phz_labels`](https://github.com/gabenespoli/phzlab/blob/master/phz_labels.m): Add names to each trial of epoched data.
- [`phz_norm`](https://github.com/gabenespoli/phzlab/blob/master/phz_norm.m): Normalize across specified grouping variables.
- [`phz_proc`](https://github.com/gabenespoli/phzlab/blob/master/phz_proc.m): Apply many processing functions in one step.
- [`phz_rectify`](https://github.com/gabenespoli/phzlab/blob/master/phz_rectify.m): Full- or half-wave rectification.
- [`phz_smooth`](https://github.com/gabenespoli/phzlab/blob/master/phz_smooth.m): Sliding window averaging (incl. RMS)
- [`phz_transform`](https://github.com/gabenespoli/phzlab/blob/master/phz_transform.m): Transform data (e.g., square root, etc.)
- [`phz_reject`](https://github.com/gabenespoli/phzlab/blob/master/phz_reject.m): Mark trials with values exceeding a threshold or SD.

## Analysis

These functions deal with selecting and summarizing data in various ways.

- [`phz_subset`](https://github.com/gabenespoli/phzlab/blob/master/phz_subset.m): Mark data only from specified grouping variables.
- [`phz_region`](https://github.com/gabenespoli/phzlab/blob/master/phz_region.m): Keep only data from a certain time region.
- [`phz_feature`](https://github.com/gabenespoli/phzlab/blob/master/phz_feature.m): Convert data to the specified feature.
- [`phz_summary`](https://github.com/gabenespoli/phzlab/blob/master/phz_summary.m): Average across grouping variables.

## Visualization and Export

These functions are used plot data in various ways, and to export data frames
as csv files.

- [`phz_plot`](https://github.com/gabenespoli/phzlab/blob/master/phz_plot.m): Visualize data as line or bar graphs.
- [`phz_review`](https://github.com/gabenespoli/phzlab/blob/master/phz_review.m): Inspect individual trials.
- [`phz_writetable`](https://github.com/gabenespoli/phzlab/blob/master/phz_writetable.m): Export features as a CSV file (e.g., for R).

## Specialty Functions

These functions are provided as utilities to help with tasks not directly
related to PHZLAB per se.

- [`phzFFR_equalizeTrials`](https://github.com/gabenespoli/phzlab/blob/master/phzFFR_equalizeTrials.m): Equalize the number of trials of each polarity.
- [`phzFFR_summary`](https://github.com/gabenespoli/phzlab/blob/master/phzFFR_summary.m): Add or subtract polarities.
- [`phzFFR_plot`](https://github.com/gabenespoli/phzlab/blob/master/phzFFR_plot.m): Summary plot for FFR data.
- [`phzFFR_exportBT`](https://github.com/gabenespoli/phzlab/blob/master/phzFFR_exportBT.m): Export data to [Brainstem Toolbox](http://www.brainvolts.northwestern.edu/).
- [`phzBiopac_transform`](https://github.com/gabenespoli/phzlab/blob/master/phzBiopac_transform.m): Convert data by gain and desired units.
- [`phzBiopac_readJournalMarkers`](https://github.com/gabenespoli/phzlab/blob/master/phzBiopac_readJournalMarkers.m): Read marker times from Biopac AcqKnowledge journal text.
- [`phzUtil_findAudioMarkers`](https://github.com/gabenespoli/phzlab/blob/master/phzUtil_findAudioMarkers.m): Search for audio onsets in a signal.
