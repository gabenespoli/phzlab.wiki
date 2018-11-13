One of the goals of PHZLAB is to be able quickly switch between different analysis pipelines. However, some processing routines (e.g., filtering) are irreversible; testing different filtering parameters thus requires making a copy of the `PHZ` variable and filtering each one differently. To solve this problem, PHZLAB allows the specification of *presets* which can be called from the `phz_plot` and `phz_writetable` functions (see the helps sections of these functions for the syntax).

Presets are specified by creating the field `plots` or `tables` in `PHZ.lib`, the fields of which are the preset names (e.g., `PHZ.lib.plots.preset1`). The preset should be a struct with fields that match the parameter names of the corresponding function.  For example, consider the following code that creates two presets for the purpose of comparing a rejection threshold of 10 vs 20.

```matlab
PHZ.lib.tables.rej10.reject = 10;
PHZ.lib.tables.rej20.reject = 20;
phz_plot(PHZ, 'rej10')
phz_plot(PHZ, 'rej20')
```

