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

In this study, we present a new open-source R package `rtorf`, 
to read, process, select, and plot NOAA Observation Package (ObsPack)
data products. We use a methane ObsPack data product as an example
in this code base, but it can be easily modified to analyze ObsPack
products for other greenhouse gasses. The R package starts with 
creating a catalog of all ObsPack files in each product. It then 
reads all files and creates one database. While reading each ObsPack 
file, it extracts site elevation and time zone information from the 
file header and calculates sampling altitude in meters above ground 
level and local time for individual events. Finally, it 
processes and selects observations for inverse modeling purposes. 
This package imports functions from the data.table R package, which 
contains C bindings with parallel implementation via Open-MP 
[@dt]. `rtorf` provides functions 
to perform these tasks in a transparent and efficient way, 
supporting open-source communities in environmental sciences.

The world is experiencing accelerated global warming
due to the accumulation of greenhouse gases (GHG)
since the industrial revolution [@us2018].
Greenhouse gas observations are critical to monitor the state of the
atmosphere, quantify present and historical emissions, and understand 
global climate change. 
During the 21st Conference of Parties (COP21), the Paris 
Accord was established as a multilateral effort to reduce greenhouse emissions
in order to limit the temperature increment to 1.5 degrees
[@rhodes20162015]. 
Methane is the second largest contributor, after carbon dioxide, to the
radiative forcing of long-lived greenhouse gases [@aggi].
Furthermore, methane has a 9 year lifetime and a
global warming potential of 30 over 100 years [@epagwp], with
an effective radiative forcing of 0.57 W m$^{-2}$ in 2025 [@aggi].
Hence, in the 26th version of the COP conference 
[@hunter2021glasgow], the 
Global Methane Pledge was signed with the aim of reducing at least 
methane emissions by 30\% from 2020 levels by 2030, with
the U.S. as one of the initial parties [@wh]. Therefore, monitoring $CH_4$ observations,
emissions and sinks has become critical. NOAA 
ObsPack data has been used to 
support many studies. For instance, 
the global methane budget for the year 2017 was 596 Tg yr$^{-1}$,
in agreement with other studies
[@saunois2020global;@saunois2016global].
@lu2021global characterized global methane emissions 
between 2014 and 2017, including a comparison with Greenhouse gases 
Observing SATellite (GOSAT) data 
[@saunois2016global].
At regional scale, @lu2022methane and @lei performed another study focused
on North America using local emissions inventories as priors.

<!-- 2. Importance of greenhouse gases observations -->
<!-- 3. NOAA - mandate by congress - Obspack -->

The National Oceanic and Atmospheric Administration (NOAA) and its
Global Monitoring Laboratory (GML) has the mission of acquiring,
evaluating and making available long-term records of atmospheric gases[^1].
To achieve that goal, GML gathers its own and other laboratories'
data, releasing observations in a compendium named ObsPack
[@masarie2014obspack]. Specifically, the $CH_4$ ObsPack GLOBALVIEW+
is a comprehensive product consisting of observations from aircraft, 
ships, surface stations, towers and aircores.
ObsPack includes a descriptor named `datasetid` covering:
aircraft-pfp, aircraft-insitu, aircraft-flask, surface-insitu,
surface-flask, surface-pfp, tower-insitu, aircore, shipboard-insitu,
and shipboard-flask. An ObsPack product generally contains hundreds of files, each of which 
has different sampling frequencies, hours, and attributes.
It takes time and effort to develop tools to read and process 
each ObsPack product and select observations of interest for specific 
modeling and data analysis purposes. 

The NOAA ObsPack data is delivered to the public as NetCDF and 
text files [@masarie2014obspack]. The structure of the files, including descriptor fields,
depends on the type of file. For instance, the metadata
from aircraft is different from that of surface stations, but all the files
include concentrations and other critical fields. 
Given the complexity of the ObsPack format, reading and analyzing the data
can be cumbersome. The `rtorf` package provides the 
GHG science and research community with a transparent and efficient tool to 
process ObsPack products for GHG modeling and analyses. 
In this manuscript we present `rtorf`, an R package to read,
process and plot NOAA ObsPack data, software that is useful and needed
by the community [@R]. For this release, we are 
focused on the $CH_4$ ObsPack GLOBALVIEW+ product.
The general process consists of creating a 
summary of the ObsPack files, reading them in an iteration process, 
filtering, and generating another output and plots.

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

`rtorf` is a collection of functions organized together to read and 
process ObsPack files. The general process 
consists of creating a 
summary of the ObsPack files, reading them in an iteration process, 
filtering and generating another output. As the $CH_4$ ObsPack GLOBALVIEWplus 6.0,
the product used in this manuscript, includes a dataid, we produced
a guide for each of them available at https://atmoschem.github.io/rtorf.
Then, in this manuscript we present the processing of `aircraft-insitu`.
The ObsPack product in this case is `obspack_ch4_1_GLOBALVIEWplus_v6.0_2023-12-01`.



## Summary 

We first call the libraries `rtorf` and `data.table`. Most objects returned
by `rtorf` are of class `data.table`. Then, we define the datasetid to be 
identified in the name of the files inside the directory with data. 
This process prints a summary of the data and, if the logical argument verbose
is `TRUE`, prints the file being read in each iteration; the default is `FALSE`.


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

```
## Number of files of index: 479
##               sector     N
##               <char> <int>
##  1:     aircraft-pfp    42
##  2:  aircraft-insitu    17
##  3:    surface-flask   106
##  4:   surface-insitu   121
##  5:   aircraft-flask     4
##  6:          aircore     1
##  7:      surface-pfp    33
##  8:     tower-insitu   150
##  9:  shipboard-flask     4
## 10: shipboard-insitu     1
## 11:    Total sectors   479
## Detected 203 files with agl
## Detected 276 files without agl
```

Once the index of files is built, we can read each file. As we are directing to the
nc directory in ObsPack, with NetCDF files inside, we use the function 
`obs_read_nc`. This function dumps the NetCDF information into a data.table 
with `long` format [@Silge2016]. As the global attributes in
the NetCDF would result in a data.table with too many columns, we used
the argument `att` equal to FALSE, which is the default.
In ground-based datasetid the `solar_time` array is available.
This is useful to select specific observations; for more information check
the site documentation. At the moment, this array is not available for aircraft
observations, hence we select `FALSE`. In this case, we select `verbose` equal
to `TRUE` to see the name of the files being read.


``` r
datasetid <- "aircraft-insitu"
df <- obs_read_nc(index = index, categories = datasetid,
                  att = FALSE, solar_time = FALSE, verbose = TRUE)
```

```
## Searching aircraft-insitu...
## 1: ch4_above_aircraft-insitu_1_allvalid.nc
## 2: ch4_act_aircraft-insitu_428_allvalid-b200.nc
## 3: ch4_act_aircraft-insitu_428_allvalid-c130.nc
## 4: ch4_ajax_aircraft-insitu_429_allvalid.nc
## 5: ch4_cob2003b_aircraft-insitu_59_allvalid.nc
## 6: ch4_eco_aircraft-insitu_1_allvalid.nc
## 7: ch4_hip_aircraft-insitu_59_allvalid.nc
## 8: ch4_iagos-caribic_aircraft-insitu_457_allvalid.nc
## 9: ch4_iagos-core_aircraft-insitu_45_allvalid.nc
## 10: ch4_korus-aq_aircraft-insitu_428_allvalid-dc8.nc
## 11: ch4_man_aircraft-insitu_1_allvalid.nc
## 12: ch4_orc_aircraft-insitu_3_allvalid-merge10.nc
## 13: ch4_seac4rs_aircraft-insitu_428_allvalid-ER2.nc
## 14: ch4_seac4rs_aircraft-insitu_428_allvalid-dc8.nc
## 15: ch4_start08_aircraft-insitu_59_allvalid.nc
## 16: ch4_tom_aircraft-insitu_1_allvalid.nc
## 17: ch4_ugd_aircraft-insitu_1_allvalid.nc
```

The resulting `data.table` contains 60 columns and 
3,158,223 observations. 
Furthermore, the size of the `data.table` is 2179.8 Mb.
The data includes observations between 2003 and 
2022. Now we can define some parameters to filter our data,
like the year 2020 and spatially data below 8000 meters above sea level (masl) and
focused over North America. Nevertheless, it can be modified for any region.


``` r
df <- df[year == 2020 & altitude_final < 8000 & latitude < 80 &
           latitude > 10 & longitude < -50 & longitude > -170]
```

Now we have a `data.table` that contains 60 columns and 
13,497 observations. The size of the `data.table` is 
8.5 Mb. Sometimes the data can already be
filtered every 20 seconds or for a different period of time.
However, raw data can be available on a second-by-second basis. 
In this case we may need to aggregate data. In this example, we can add a column
of time in "POSIXct" format and cut the seconds every 20 seconds.
Usually, aircraft observations are every second. Then,
we can simplify the data by calculating averages every 20 seconds.
We perform this task by cutting time every 20 seconds. Then,
we add a new column with the mandatory name `key_time`, which 
will be used to aggregate data with "POSIXct" class, but every 20 seconds.


``` r
df <- obs_addtime(df)
```

```
## Adding timeUTC
## Adding timeUTC_start
## Adding timeUTC_end
## Found time_interval
```


``` r
df$sec2 <- obs_freq(x = df$second,
                    freq = seq(0, 59, 20))
df$key_time <- ISOdatetime(year = df$year, month = df$month, day = df$day,
                           hour = df$hour, min = df$minute, sec = df$sec2,
                           tz = "UTC")
df[1, c("timeUTC", "key_time")]
```

```
##                timeUTC            key_time
##                 <POSc>              <POSc>
## 1: 2020-01-08 22:59:55 2020-01-08 22:59:40
```

Now we can aggregate the data using the function `obs_agg`. The argument cols
indicates which columns will be averaged. Then, we add local time with the 
function `obs_addltime` and we reorder the data.table.


``` r
df2 <- obs_agg(df, 
               cols =  c("year", "month", "day", "hour", "minute",
                         "second", "time", "time_decimal",  "value",
                         "latitude", "longitude", "altitude_final",
                         "pressure", "u", "v", "temperature",
                         "type_altitude"))
```

```
## Adding time
```


``` r
df3 <- obs_addltime(df2)
setorderv(df3, cols = c("site_code", "timeUTC"),
          order = c(-1, 1))
```

## Solar or local time 

Identifying the local time is important for atmospheric reasons. Sometimes
we need observations when the Planetary Boundary Layer is high,
so that the concentrations are well distributed, in general 
around 2:00pm, when the planetary boundary layer is higher. 
In `rtorf` we use a hierarchical approach
based on the availability of critical information.
Basically, if the solar time array is available, we use
the function `obs_addstime`. In the negative case,
`rtorf` searches for the metadata `site_utc2lst` to convert
UTC time to local. Finally, in the absence of the mentioned data,
we calculate an approximation of the local time
using the geographical coordinates, as:

$$
lt = UTC + longitude/15 * 60 * 60
$$
Where $lt$ is the local time, $UTC$ the time,
and $longitude$ the coordinate.

Now we have the data processed and ready to be exported. `rtorf` includes 
a number of functions to save the data in tabulated format as text, csv and 
CSVY[^3], which are csv files with a YAML header. These functions can be seen in the documentation.

## Plots

In this last part of the manuscript we will show some visualizations. We included
a function named `obs_plot` which plots data in long format using R base functions.
Here we see data for the month of March 2020. This useful function allows several
sites to be plotted and prints the x-axis range.


``` r
obs_plot(df3[month == 3], time = "timeUTC", yfactor = 1e9, 
         type = "b", xlab = "UTC time", ylab = expression(CH[4]~ppb))
```

Finally, we show some vertical profiles for the months of January and March of 2020.
We can see that methane concentrations during March of 2020 are lower than in January.
This may be due to the implementation of lockdowns [@espinosa2023covid].
A manuscript focused on the impact of COVID-19 on methane emissions
will be submitted soon.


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
