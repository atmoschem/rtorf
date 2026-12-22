---
title: "R Tools for Observations, Receptors and Footprints (rtorf) for processing atmospheric observations"
tags:
  - R
  - GHG
  - NOAA
  - ObsPack
  - HYSPLIT
  - inverse modelling
authors:
  - name: Sergio Ibarra-Espinosa
    orcid: 0000-0002-3162-1905
    affiliation: "1, 2" # (Multiple affiliations must be quoted)
affiliations:
 - name: Cooperative Institute for Satellite Earth System Studies (CISESS) / Earth System Science Interdisciplinary Center (ESSIC), University of Maryland
   index: 1
 - name: NOAA Air Resources Laboratory
   index: 2
citation_author: Ibarra-Espinosa
date: 8 December 2026
year: 2026
bibliography: paper/mybibfile.bib
output: rticles::joss_article
csl: paper/apa.csl
journal: JOSS
---

# Summary

We present `rtorf`, an open-source R package to read, process, select, and plot
NOAA Observation Package (ObsPack) data products. We use a methane ObsPack
product as an example, but the package works for other greenhouse gases. It
starts by cataloguing all ObsPack files in a product, reads them into one
database, and while reading it extracts site elevation and time zone from each
file header and calculates sampling altitude in metres above ground level and
local time for each observation. It then processes and selects observations for
inverse modelling. `rtorf` uses the data.table R package, which contains C
bindings with OpenMP parallelisation [@dt], so the work is fast and every step
is visible in the output.

Observations are what place a global warming picture at a specific place and
time. Since the industrial revolution greenhouse gases (GHG) have accumulated
in the atmosphere [@us2018], and the Paris Accord, agreed at COP21, is the
multilateral effort to limit the temperature increase to 1.5 degrees
[@rhodes20162015]. Methane is the second largest contributor after carbon
dioxide to the radiative forcing of long-lived greenhouse gases [@aggi]. It has
a 9 year lifetime and a global warming potential of 30 over 100 years
[@epagwp], with an effective radiative forcing of 0.57 W m$^{-2}$ in 2025
[@aggi]. The Global Methane Pledge, signed at COP26 [@hunter2021glasgow], aims
to cut methane emissions by at least 30\% from 2020 levels by 2030, with the
U.S. as one of the initial parties [@wh]. Tracking $CH_4$ observations,
emissions and sinks now matters. NOAA ObsPack data already supports that work.
The global methane budget for 2017 was 596 Tg yr$^{-1}$, in agreement with
other studies [@saunois2020global;@saunois2016global]. @lu2021global
characterized global methane emissions between 2014 and 2017 and compared them
with Greenhouse gases Observing SATellite (GOSAT) data [@saunois2016global],
and @lu2022methane and @lei focused on North America using local emission
inventories as priors.

NOAA and its Global Monitoring Laboratory (GML) have the mission of acquiring,
evaluating and making available long-term records of atmospheric gases[^1].
GML gathers its own and other laboratories' data and releases them in ObsPack
[@masarie2014obspack]. The $CH_4$ ObsPack GLOBALVIEW+ product holds
observations from aircraft, ships, surface stations, towers and aircores. Its
`datasetid` descriptor covers aircraft-pfp, aircraft-insitu, aircraft-flask,
surface-insitu, surface-flask, surface-pfp, tower-insitu, aircore,
shipboard-insitu and shipboard-flask. A product holds hundreds of files, each
with its own sampling frequency, hours and attributes, so building a reader for
one product takes real effort.

ObsPack arrives as NetCDF and text files [@masarie2014obspack]. The file
structure, including the descriptor fields, depends on the type of file: an
aircraft file carries different metadata from a surface station, though all
files hold concentrations and other critical fields. Reading and analysing the
format is cumbersome. `rtorf` gives the GHG research community a transparent
and efficient tool to process ObsPack products for modelling and analysis
[@R]. This release focuses on the $CH_4$ ObsPack GLOBALVIEW+ product. The
general process is to create a summary of the ObsPack files, read them in an
iteration process, filter, and generate another output and plots.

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
run HYSPLIT or STILT [@stein2015noaa; @lin2003near], this replaces repeated
per-file handling with a documented path from ObsPack to model input.

# Installation

To install `rtorf`, the user must have installed the R package 
remotes and run the following script. This process will install 
all the required dependencies, such as data.table, `cptcity`, an R 
package with more than 7000 color palettes, and `lubridate`, a package 
to manage time and dates [@lu;@cpt]. Then, we call the libraries
to load the functions into the environment. `rtorf` is hosted on GitHub,
which allows the package installation to be checked on several 
operating systems. To get a general view of `rtorf`, the reader can view the 
online diagram of the package[^2].


``` r
remotes::install_github("atmoschem/rtorf")
```


# Overview

`rtorf` groups functions that together read and process ObsPack files. The
process is the same throughout: build a summary of the files, read them in a
loop, filter, and write the result or plot it. The $CH_4$ ObsPack
GLOBALVIEWplus 6.0 product used here carries a `datasetid` for each of its
ten sectors, and there is a guide for each one at
https://atmoschem.github.io/rtorf. This manuscript walks through
`aircraft-insitu`, using the product
`obspack_ch4_1_GLOBALVIEWplus_v6.0_2023-12-01`.

## Summary

Load `rtorf` and `data.table`, since most objects returned by `rtorf` are
`data.table` objects, and list the `datasetid` values to look for in the file
names. `obs_summary()` builds the index. Set `verbose = TRUE` to print it; the
default is `FALSE`.

``` r
library(rtorf)
library(data.table)
cate = c("aircraft-pfp","aircraft-insitu", "aircraft-flask", 
         "surface-insitu", "surface-flask", "surface-pfp", "tower-insitu", 
         "aircore", "shipboard-insitu","shipboard-flask") 
```

``` r
obs <- "obspack_ch4_1_GLOBALVIEWplus_v6.0_2023-12-01/data/nc/"
```

``` r
index <- obs_summary(obs = obs, 
                     categories = cate)
```

With the index built, read the files. The product here is NetCDF, so we use `obs_read_nc()`. It returns a `data.table` in long format [@Silge2016].
Global attributes would add too many columns, so `att` stays `FALSE`, its
default. Ground-based sectors carry a `solar_time` array, useful for
selecting observations; aircraft sectors do not, so we set it to `FALSE`.
`verbose = TRUE` reports each file as it is read. The printed output is not
shown here.

``` r
datasetid <- "aircraft-insitu"
df <- obs_read_nc(index = index, categories = datasetid,
                  att = FALSE, solar_time = FALSE, verbose = TRUE)
```

``` r
df <- df[year == 2020 & altitude_final < 8000 & latitude < 80 &
           latitude > 10 & longitude < -50 & longitude > -170]
```

`df` now has 60 columns and 13,497
observations for 2020 below 8000 m above sea level over North America, and
weighs 8.5 Mb. A product may already be
averaged, but aircraft data often arrive every second. `obs_addtime()` adds a
`POSIXct` timestamp, `obs_freq()` cuts the seconds into 20 s bins, and
`key_time` marks the bin each record belongs to.

``` r
df <- obs_addtime(df)
```

``` r
df$sec2 <- obs_freq(x = df$second,
                    freq = seq(0, 59, 20))
df$key_time <- ISOdatetime(year = df$year, month = df$month, day = df$day,
                           hour = df$hour, min = df$minute, sec = df$sec2,
                           tz = "UTC")
df[1, c("timeUTC", "key_time")]
```

`obs_agg()` averages the columns named in `cols` over each 20 s bin,
`obs_addltime()` adds local time, and the table is ordered by site and time.

``` r
df2 <- obs_agg(df, 
               cols =  c("year", "month", "day", "hour", "minute",
                         "second", "time", "time_decimal",  "value",
                         "latitude", "longitude", "altitude_final",
                         "pressure", "u", "v", "temperature",
                         "type_altitude"))
```

``` r
df3 <- obs_addltime(df2)
setorderv(df3, cols = c("site_code", "timeUTC"),
          order = c(-1, 1))
```

## Solar or local time

Local time matters for atmospheric work. Observations taken when the
planetary boundary layer is deep, around 14:00 local, sample a well-mixed
column. `rtorf` resolves local time in three steps: use the `solar_time`
array with `obs_addstime()` when the product has it, otherwise convert UTC
with the `site_utc2lst` metadata, and otherwise estimate it from longitude:

$$
lt = UTC + longitude/15 * 60 * 60
$$

where $lt$ is the local time, $UTC$ the time and $longitude$ the coordinate.

The processed data are ready to export. `rtorf` writes text, csv and
CSVY[^3], a csv with a YAML header; the functions are listed in the
documentation.

## Plots

`obs_plot()` plots long-format data with base R, and prints the x-axis range
so several sites can share one figure. Here it is for March 2020.

``` r
obs_plot(df3[month == 3], time = "timeUTC", yfactor = 1e9, 
         type = "b", xlab = "UTC time", ylab = expression(CH[4]~ppb))
```

Last, the vertical profiles for January and March 2020. March methane is lower
than January, likely because of the lockdowns [@espinosa2023covid]. A
manuscript on the COVID-19 impact on methane emissions is in preparation.

``` r
x <- df3
x$ch4 <- x$value*1e+9
obs_plot(x, time = "ch4",  y = "altitude_final",  colu = "month", n = c(1, 3),
         type = "b",  xlab = expression(CH[4]~ppb),  ylab = "altitude (m)")
```

\begin{figure}

{\centering \includegraphics[width=0.9\linewidth]{paper/paper_files/obsplot_ts} \includegraphics[width=0.9\linewidth]{paper/paper_files/obsplot_alt} 

}

\caption{Example visualizations generated by a) Time series of CH4 concentrations for the IAGOS site on March 2, 2020. (b) Vertical profiles of CH4 concentrations from January (labeled '1') and March (labeled '3') 2020, illustrating the package's ability to compare different time periods.}\label{fig:unnamed-chunk-1}
\end{figure}

# HYSPLIT

`rtorf` also provides functions to run the HYSPLIT (Hybrid Single-Particle Lagrangian Integrated Trajectory) model [@stein2015noaa], through `obs_hysplit_control`, `obs_hysplit_ascdata`
and `obs_hysplit_setup`. These functions were designed to be used inside programs
and run using `rslurm` for parallel processing[^4]. This capability is particularly valuable for in-depth analysis of atmospheric observations, helping to interpret measurement data in the context of air mass histories and contributing to more robust emission quantifications and atmospheric model evaluations.

## Future work

We are currently porting `rtorf` to Python into a package named `pytorf`[^5].

[^1]: https://gml.noaa.gov/
[^2]: https://gitdiagram.com/atmoschem/rtorf
[^3]: https://github.com/csvy/csvy.github.io
[^4]: https://atmoschem.github.io/rtorf/articles/hysplit.html
[^5]: https://github.com/atmoschem/pytorf

# State of the field

NOAA distributes ObsPack products with format documentation and example
readers [@masarie2014obspack]. The readers are tied to one product version and
one file type, and the analyst still reconciles variable names, timestamps and
altitude conventions across the ten `datasetid` categories. On the transport
side, HYSPLIT [@stein2015noaa] and STILT [@lin2003near] compute trajectories
and footprints from a receptor supplied by hand. The gap is the join, and it
is usually closed with per-project scripts that are rarely written down.
`rtorf` closes it without replacing either end: it implements no transport
model, and each stage is exposed separately so a group already running HYSPLIT
or STILT can adopt one part.

# Software design

*Long tables.* Every reader returns a long-format `data.table` [@dt], which
keeps second-scale aircraft records in memory and lets one filtering expression
cover all sectors.

*Altitude reference.* Headers report height above ground in some categories and
above sea level in others. `rtorf` resolves the reference into `altitude_final`
and `type_altitude`, and falls back to a documented rule when the header value
is missing rather than assuming a convention silently.

*Time resolution.* Local and solar time follow a hierarchy: the `solar_time`
array when the product provides it, then the site `site_utc2lst` metadata, then
an approximation from longitude.

*Footprints.* `PARTICLE.DAT` can be gridded by histogram or kernel density
estimation, or replaced by the HYSPLIT binary concentration output, which
conserves mass by construction and removes the bin width or bandwidth choice.
Control, setup and ASCDATA files are written by functions, `obs_footname()`
makes each output traceable to its observation, and `rslurm` dispatches runs.
The package has a testthat suite, continuous integration, a changelog and one
worked article per measurement sector.

# Research impact statement

`rtorf` is used in the author's research to process the NOAA CH4 ObsPack
GLOBALVIEWplus product and to prepare HYSPLIT footprint runs. Realized impact
at the time of writing is concentrated in the author's group. The signals JOSS
asks of a single-author project are present: public since April 2023 with 225
commits, MIT licence, continuous integration, a test suite, a changelog, and a
worked article for every measurement sector at https://atmoschem.github.io/rtorf.

# AI usage disclosure

Generative AI tools were used for code assistance and for editing and language
improvement in this manuscript. The author defined the scope, the design and
the scientific decisions. AI-assisted code was exercised by the test suite and
the continuous integration build, and AI-assisted text was checked against the
behaviour of the software and the cited literature.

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
