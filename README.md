# UKMO_system_diff_phase
Code to identify the system differential phase of the UK met office radars

## Running:

Not particularly sohpisticated at this point. Change settings in config.py, then run `bash submit_jobs.sh`

For all radars use the line `radars = list(radar_number_map.keys())`.

If you want to change the acutal "drizzle" filtering parameters, go and look at lines `88-90 of diff_phase_estimator.py`, however, further filtering can be applied post-hoc (see below).

## Output

The code saves all the drizzle at the requested ranges as a netcdf file. The root directory `'/gws/ssde/j25a/ncas_radar/vol1/tommy/sys_diff_phase_estimates/raw_extracts/'`, and then the sub-directories are /radar/year/day/time. At the bottom of this tree will be one file for each elevation angle specified.

Inside the netcdef file the data is coordinated by the same values as the file structure (date, time, elevation), plus range and azimuth. Having these coordinates allows for concatenation of datasets between selected folders, and targetted analysis of specific azimuths. 

PhiDP, Ze, Zdr and Rhv are all recorded, to allow for further filtering if needed.

## Analysis

The analysis is very simple - take the modal value of phiDP over the range of coordinates you are interested in. Data is aggregated to be hourly, and then only hours where > 2% data points are drizzle is used.

Exampe code is provided to analyse data from Chenies in 2019 in `test_analysis.ipynb`. 

Due to the limitations of the notebook server, this only looks at 36 random days throughout the year. A script to do the same could look at the full year.


**NB** for a full analysis, I would recommend applying a monthly smoothing window, with a minimum of at least four points required for an output. The code to do this is commented out in the analysis notebook.