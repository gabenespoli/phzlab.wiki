*Welcome to the PHZLAB wiki! See the sidebar for the table of contents.*

# Introduction to PHZLAB

This page is a good place to start learning PHZLAB. Here I present a kind of philosophical overview of how it works. Since there is no graphical user interface (GUI) PHZLAB can only be used via the command line or custom scripts, instead of clicking on buttons and menu items. It is my hope that this page will help you understand how PHZLAB represents your data and how its functions are structured, so that writing a custom script is just as easy as clicking through menus.

PHZLAB was created to analyze multi-trial time-series data (a trials-by-time numeric matrix, in MATLAB speak), and revolves around a single struct variable, `PHZ`. In addition to holding the actual data (in the `PHZ.data` field) the `PHZ` struct holds a number of metadata elements, such as the participant number each trial belongs to, the epoch times you used, or the complete history of PHZLAB functions that have touched this `PHZ`.

## The PHZ struct

To create a blank `PHZ` struct, type the following into a MATLAB command window:

```matlab
>> PHZ = phz_create('blank')
```

This will create a variable named `PHZ` and display its contents, like below:

```matlab
  PHZ structure created.

PHZ =

  struct with fields:

          study: ''
       datatype: ''
    participant: -
          group: -
      condition: -
        session: -
         trials: -
         region: [1x1 struct]
          times: []
           data: []
          units: ''
          srate: []
           resp: [1x1 struct]
           proc: [1x1 struct]
            lib: [1x1 struct]
            etc: [1x1 struct]
        history: {'29-Oct-2018 11:36:25 phz_create.m>> PHZ structure created.'}
```

### PHZ Fields

| Field       | Type                          | Description                                                                                                                                                                                                                                                                                                                                                                                                            |
| ----------- | --------------------------    | -----------                                                                                                                                                                                                                                                                                                                                                                                                            |
| study       | string                        | Name of the study. Not currently used by PHZLAB.                                                                                                                                                                                                                                                                                                                                                                       |
| datatype    | string                        | The type of data in `PHZ.data`, such as 'EMG' or 'FFR'. Used to label plots.                                                                                                                                                                                                                                                                                                                                           |
| participant | categorical                   | A list of unique participant labels contained in this `PHZ`. Note that this list is only as long as the number of participants, and not the number of trials (as in `PHZ.lib.tags.participant`). `PHZ.participant` is basically equal to `unique(PHZ.lib.tags.participant)`.                                                                                                                                          |
| group       | categorical                   | As above.                                                                                                                                                                                                                                                                                                                                                                                                              |
| condition   | categorical                   | As above.                                                                                                                                                                                                                                                                                                                                                                                                              |
| session     | categorical                   | As above.                                                                                                                                                                                                                                                                                                                                                                                                              |
| trials      | categorical                   | As above.                                                                                                                                                                                                                                                                                                                                                                                                              |
| region      | struct of numerics, or string | By default `PHZ.region` is a struct with fields `baseline`, `target`, `target2`, `target3`, and `target4`. Each field is a 1x2 numeric of the time limits of the given region, in seconds. If the `phz_region` function is used to restrict `PHZ.data` to one of the regions, `PHZ.region` is changed to a string containing either the name of the region (e.g., 'target') or the manually-specified time limits. |
| times       | numeric                       | A list of times, in seconds, corresponding to each sample in `PHZ.data`. Should be the same length as the number of columns in `PHZ.data` (i.e., `length(times) == size(PHZ.data, 2)`).                                                                                                                                                                                                                               |
| data        | numeric                       | A trials-by-time array of data. Each row is a single trial, and each column is a single sample.                                                                                                                                                                                                                                                                                                                        |
| units       | string                        | Units of the data in `PHZ.data`.                                                                                                                                                                                                                                                                                                                                                                                       |
| srate       | numeric                       | Sampling rate of the data, in Hz.                                                                                                                                                                                                                                                                                                                                                                                      |
| resp        | struct                        | A place to store non-time-series data that relate to each trial. Fields are described below.                                                                                                                                                                                                                                                                                                                           |
| proc        | struct                        | When some processing is run on `PHZ.data`, a copy of the settings used are stored here. The idea is that you could recreate a PHZLAB analysis pipeline from only the information in `PHZ.proc`. Each field is named by the function that was used, e.g., calling `phz_filter` will add the field `PHZ.proc.filter`, containing fields with the settings that were used.  |
| lib         | struct                        | Contains "system" type variables. Namely `tags` and `spec`, described below.                                                                                                                                                                                                                                                                                                                                           |
| etc         | struct                        | Empty. This is for any other information you would like to keep with this `PHZ`. PHZLAB never touches this field.                                                                                                                                                                                                                                                                                                      |
| history     | cell                          | List of strings that form a log of everything that has happened to this `PHZ`. Unlike `PHZ.proc`, `PHZ.history` also includes information about when the file was saved or loaded, metadata changes, and timestamps.                                                                                                                                                                                                   |

### PHZ.resp Fields

These fields are intended to hold participants' behavioural responses to each trial. There is space for 5 responses, as well as the accuracy and reaction time of each. These fields be filled manually (i.e., PHZLAB will not do this for you). Having these data in the `PHZ` allows you to 1) plot these data, and 2) subset the physiological data (`PHZ.data`) according to accuracy or reaction time.

| Field  | Type    | Description                                                                                                                     |
| ------ | ------- | -----------                                                                                                                     |
| q1     | cell    | A list, the same length as the number of trials in `PHZ.data`, of the participant's behavioural response to "question 1". |
| q1_acc | numeric | A list, the same length as the number of trials in `PHZ.data`, with the accuracy of the participant's answer. |
| q1_rt  | numeric | A list, the same length as the number of trials in `PHZ.data`, with the reaction time of the participant's response. |

### PHZ.lib Fields

These fields hold information that is used frequently by PHZLAB's functions. `PHZ.tags` is used to differentiate trials from one another based on the various grouping variables (participant, group, condition, session, trials). It should contain a label for each trial.

The reason these tags are 'hidden' in the lib field is that when you type `PHZ` in the MATLAB command window, you can quickly see what trial types and conditions are represented in this dataset. For example, if there are 6 different trials in this dataset from two different participants, maybe `PHZ.lib.tags.participant = [1 1 1 2 2 2]`, which means that `PHZ.participant = [1 2]`. These fields are automatically created by PHZLAB (in `phz_check.m`). If you wish to manually edit some tags, edit the vectors in `PHZ.lib.tags` and then run `phz_check`.

`PHZ.spec` is used for plotting, and contains information about the colour and line type (e.g., solid, dotted, etc.) for each group in the grouping variable.

| Field            | Type                       | Description                                                                                                                     |
| ---------------- | -------------------------- | -----------                                                                                                                     |
| tags.participant | categorical                | A list, the same length as the number of trials in `PHZ.data`, which labels each trial as coming from a particular participant. |
| tags.group       | categorical                | As above.                                                                                                                       |
| tags.condition   | categorical                | As above.                                                                                                                       |
| tags.session     | categorical                | As above.                                                                                                                       |
| tags.trials      | categorical                | As above.                                                                                                                       |
| spec.participant | cell of strings            | A list of plotting specifications for each group of the participant grouping variable. Should be the same length as `PHZ.participant`; i.e., the number of unique values in `PHZ.lib.tags.participant`. See `help phz_plot` for details about the actual spec values. |
| spec.group       | cell of strings            | As above.                                                                                                                       |
| spec.condition   | cell of strings            | As above.                                                                                                                       |
| spec.session     | cell of strings            | As above.                                                                                                                       |
| spec.trials      | cell of strings            | As above.                                                                                                                       |
| spec.region      | cell of strings            | As above, but for colouring the background of each region. |

### Presets (PHZ.lib.plots & PHZ.lib.tables)

One of the goals of PHZLAB is to be able quickly switch between different analysis pipelines. However, some processing routines (e.g., filtering) are irreversible; testing different filtering parameters thus requires making a copy of the `PHZ` variable and filtering each one differently. To solve this problem, PHZLAB allows the specification of *presets* which can be called from the `phz_plot` and `phz_writetable` functions (see the helps sections of these functions for the syntax).

Presets are specified by creating the field `plots` or `tables` in `PHZ.lib`, the fields of which are the preset names (e.g., `PHZ.lib.plots.preset1`). The preset should be a struct with fields that match the parameter names of the corresponding function.  For example, consider the following code that creates two presets for the purpose of comparing a rejection threshold of 10 vs 20.

```matlab
PHZ.lib.tables.rej10.reject = 10;
PHZ.lib.tables.rej20.reject = 20;
phz_plot(PHZ, 'rej10')
phz_plot(PHZ, 'rej20')
```

## PHZLAB functions

Most PHZLAB functions operate on the PHZ variable and start with 'phz_'. For example:

```matlab
% subtract the mean of the baseline region
PHZ = phz_blsub(PHZ);
```

This means that a) PHZLAB can change all the metadata as well as the actual data (e.g., adding a `PHZ.proc.blsub` field), and b) function names are likely unique and won't override others. It also means that PHZLAB can run `phz_check`, which makes sure that the `PHZ` struct is in good shape. If you ever need to modify `PHZ` manually, it can be a good idea to run `PHZ = phz_check(PHZ);` afterwards.
