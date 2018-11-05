Usually you have many raw data files that you want to analyze. Sometimes you might want to change some analysis parameters that would require re-loading each raw data file. This tutorial is intended to help you solve this problem. By the end, you should have (or be able to write) a script that will loop through all of your files, load them into PHZLAB, do some preprocessing, save them as PHZ files, and collate all files into a single PHZ file.

This tutorial focuses on the looping *only*, and assumes that you already have a custom function for loading and preprocessing a single file (e.g., `my_phz_create.m`). The other example pipelines in this wiki will show you how to create this script for different kinds of data. I would recommend you get that script first before creating a looping script (e.g., `my_phz_create_loop.m`).

## Parameterizing your phz_create script



## Where are the raw data files?

## 

Get filepath of each PHZ from the PHZ struct.
