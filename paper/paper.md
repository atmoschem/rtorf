---
title: "rtorf: R tools for processing NOAA ObsPack observations and preparing HYSPLIT footprints"
tags:
  - R
  - atmospheric science
  - greenhouse gases
  - ObsPack
  - HYSPLIT
  - inverse modelling
authors:
  - name: Sergio Ibarra-Espinosa
    orcid: 0000-0002-3162-1905
    affiliation: "1, 2"
affiliations:
  - name: Cooperative Institute for Satellite Earth System Studies (CISESS) / Earth System Science Interdisciplinary Center (ESSIC), University of Maryland
    index: 1
  - name: NOAA Air Resources Laboratory
    index: 2
citation_author: Ibarra-Espinosa
date: 8 December 2026
year: 2026
bibliography: paper.bib
---

# Summary

`rtorf` is an R package for reading, processing, and plotting NOAA ObsPack
greenhouse gas observations, and for preparing receptor files for HYSPLIT
inverse modelling. ObsPack distributes measurements from aircraft, ships,
surface stations, towers, and aircores as NetCDF and text files
[@masarie2014obspack]. These observations constrain regional and global
methane budgets [@saunois2020global]. Using them requires more than opening a
file: the measurements must be placed on a common time, height, and site basis
before a transport model can use them.

The package covers that path. `obs_summary()` indexes the files in a product
and assigns each file to a measurement sector. `obs_read()` and `obs_read_nc()`
read text and NetCDF products with the same logic: they extract site metadata
from each header, including coordinates, elevation, and the local time offset,
and derive a common sampling altitude in metres above ground level or above sea
level. The result is a `data.table` [@dowle2024datatable], which keeps filtering
and aggregation practical for products with millions of records.
`obs_addtime()` and `obs_addltime()` add UTC and local time, `obs_addstime()`
returns solar time when the product provides it, and `obs_agg()` and
`obs_select_sec()` reduce records to a chosen sampling interval. `obs_plot()`
draws time series and vertical profiles, and `obs_write_csvy()` and
`obs_read_csvy()` exchange processed tables with a YAML header.

For modelling, `obs_hysplit_control()`, `obs_hysplit_setup()`, and
`obs_hysplit_ascdata()` write the CONTROL, SETUP.CFG, and ASCDATA.CFG files
that HYSPLIT needs [@stein2015noaa]. `obs_find_receptors()` checks which
expected footprints are missing, `obs_traj_foot()` turns HYSPLIT particle
output into a footprint array, and `obs_grid_simple()`, `obs_grid_cube()`, and
`obs_grid_kernel()` grid those particles with Fortran routines.
`obs_convolve()` combines a footprint with emission fluxes, `obs_nc()` writes
the result to NetCDF [@pierce2023ncdf4], and `obs_hysplit_cdump_read()` and
`obs_hysplit_cdump_nc()` convert HYSPLIT concentration files to CF-compliant
NetCDF [@eaton2023cf]. The package is written in R [@rcoreteam2024], with
`data.table` for tabular work and `lubridate` for time handling
[@grolemund2011lubridate].

# Statement of need

`rtorf` is for inverse-modelling and greenhouse gas research groups that work
with ObsPack products and need observations in a form their transport model can
consume. A single methane product can contain several hundred files from ten
measurement sectors. The files differ in sampling frequency, header metadata,
altitude reference, and time zone convention. Without software that handles
those differences, each group writes its own scripts for each sector. These
scripts are usually tied to one product version, rarely tested, and a small
header difference can place an observation at the wrong height or hour.

`rtorf` treats the whole product as one workflow. `obs_summary()` builds the
file index and identifies the sector from the file name. `obs_read()` and
`obs_read_nc()` apply one set of rules to text and NetCDF files: they read site
elevation and coordinates from each header, resolve the altitude reference into
`altitude_final` and `type_altitude`, and fall back to a documented rule when a
header value is missing. `obs_addtime()`, `obs_addltime()`, and
`obs_addstime()` give every record a UTC timestamp and a local or solar time,
so observations from different sectors can be matched to the same model hour.
`obs_select_sec()` and `obs_agg()` reduce aircraft data, which is often recorded
every second, to a common interval. The receptor functions then write the files
HYSPLIT needs and name each footprint with `obs_footname()`, so model output can
be matched back to the observation that produced it. For groups that already
run HYSPLIT or STILT [@stein2015noaa; @lin2003stilt], this replaces repeated
per-file handling with a documented path from ObsPack to model input.

# Functionality

The package follows the path from a raw product to model input. The first step
is indexing and reading. `obs_summary()` scans a directory and returns the file
path, file name, sector, and any sampling height encoded in the file name.
`obs_meta()` reads the same metadata without loading the observations.
`obs_read()` reads text products and `obs_read_nc()` reads NetCDF products.
`obs_read_nc_att()` returns global attributes and `obs_table()` summarizes
columns by site.

The second step is harmonization. `obs_addtime()` builds UTC start and end times
and checks the sampling interval. `obs_addltime()` converts UTC to local time
using the station offset when it exists and longitude otherwise.
`obs_addstime()` returns solar time, and `obs_addmtime()` converts MATLAB time.
`obs_agg()` averages selected columns over a key time, and `obs_select_sec()`
keeps the observation closest to a chosen second.

The third step is inspection and export. `obs_plot()` plots time series and
vertical profiles and can group observations by site, month, or another column.
`obs_write_csvy()` writes a table with a YAML header, and `obs_read_csvy()`
reads it back.

The fourth step is modelling. `obs_footname()` builds the expected footprint
name from the receptor time, position, and altitude. `obs_find_receptors()`
compares those names with the files already on disk so a long run can be
restarted. `obs_hysplit_control()`, `obs_hysplit_setup()`, and
`obs_hysplit_ascdata()` write the HYSPLIT configuration files, and
`obs_hysplit_control_read()` reads a CONTROL file back into a list.
`obs_traj_foot()` converts particle positions into a footprint array, and
`obs_normalize_dmass()` normalizes particle mass before gridding.
`obs_grid_simple()`, `obs_grid_cube()`, and `obs_grid_kernel()` bin or smooth
particles into regular grids, and `obs_grid_check()` compares the totals.
`obs_convolve()` multiplies a footprint by emission fluxes. `obs_foot_flip()`
and `obs_nc()` handle footprint arrays and NetCDF files.
`obs_hysplit_cdump_read()`, `obs_hysplit_cdump_nc()`, and
`obs_hysplit_cdump2nc()` read HYSPLIT concentration output and write
CF-compliant NetCDF.

# Installation and availability

`rtorf` is available from GitHub and CRAN. It requires R and the `data.table`,
`lubridate`, `cptcity`, and `ncdf4` packages. The repository includes a test
suite and a vignette for each measurement sector. The package (version 4.5.0)
is released under the MIT license.

# Acknowledgements

The author thanks Lei Hu (NOAA Global Monitoring Laboratory) for her
contribution to configuring the receptor sites, aircraft tracks and tower
locations used in the HYSPLIT footprint simulations.

This project is funded by the NOAA Climate Program Office AC4 and COM
programs (NA21OAR4310233 / NA21OAR4310234). This research was supported by
NOAA cooperative agreement NA22OAR4320151. Also, thanks to Arlyn Andrews, John
Miller, Kenneth Schuldt, Kirk Thoning and Andy Jacobson from NOAA GML.

This paper is dedicated to the memory of the author's father, Enrique Ibarra.

# References
