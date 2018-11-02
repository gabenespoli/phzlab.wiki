The following is a list of functions included in PHZLAB that can be
included in your scripts. Please refer to the help section of each function
(type `help phz_create` in the command window, or open the file and look
at the first block of comments) for a more detailed description and
examples.

## File I/O
- `phz_create`: Create a PHZ structure from a data file.
- `phz_combine`: Combine many PHZ structures into a single one.
- `phz_save`: Save a PHZ structure.
- `phz_load`: Load a PHZ structure.
- `phz_field`: Change the values of certain PHZ structure fields.

## Processing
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

## Analysis
- `phz_subset`: Mark data only from specified grouping variables.
- `phz_region`: Keep only data from a certain time region.
- `phz_feature`: Convert data to the specified feature.
- `phz_summary`: Average across grouping variables.

## Visualization and Export
- `phz_review`: Inspect individual trials.
- `phz_plot`: Visualize data as line or bar graphs.
- `phz_writetable`: Export features as a CSV file (e.g., for R).

## Specialty Functions
- `phzABR_equalizeTrials`: Equalize the number of trials of each polarity.
- `phzABR_summary`: Add or subtract polarities.
- `phzABR_plot`: Summary plot for ABR data.
- `phz_BTexport`: Export data to [Brainstem Toolbox](http://www.brainvolts.northwestern.edu/).
- `phzBiopac_transform`: Convert data by gain and desired units.
- `phzBiopac_readJournalMarkers`: Read marker times from Biopac AcqKnowledge journal text.
- `phzUtil_findAudioMarkers`: Search for audio onsets in a signal.
