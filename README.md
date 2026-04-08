# Did Beijing's "War on Pollution" Work? A Data-Driven Comparison with Delhi

## Scientific Question & Hypothesis

Is there a statistically detectable improvement in Beijing's PM2.5 trajectory attributable to its
2013–2018 policy interventions, and how does Delhi's trajectory compare over the same period?

We hypothesize that Beijing's PM2.5 concentrations show a significant structural decline
following the 2013 Air Pollution Action Plan — detectable even after controlling for
meteorological variability — while Delhi's record shows no analogous inflection point despite
repeated emergency measures, reflecting differences in policy scale and enforcement.

## Datasets

- **OpenAQ** — Ground-level PM2.5 measurements (hourly, µg/m³) for Delhi and Beijing stations:
  https://openaq.org
- **MERRA-2** (M2T1NXAER) — Gridded PM2.5 and black carbon surface mass concentration over
  South Asia and East Asia, NASA GES DISC:
  https://disc.gsfc.nasa.gov/datasets/M2T1NXAER_5.12.4
- **ERA5** — Planetary boundary layer height and 10m wind speed for meteorological detrending,
  Copernicus Climate Data Store:
  https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels

## Analysis Summary

We will retrieve daily PM2.5 from OpenAQ ground stations in Delhi and Beijing (2010–2024) using
the REST API and compute annual and monthly climatologies with Pandas, annotating Beijing's
major policy milestones (2013, 2017, 2018) on a dual-city time series. ERA5 boundary layer
height and wind speed will be used as covariates in a linear regression to meteorologically
detrend both cities' PM2.5 records, isolating the residual signal attributable to emissions
changes rather than year-to-year weather variability. Finally, we will apply a Mann-Kendall
trend test and change-point detection to Beijing's detrended series to formally identify the
structural break year, compare it against Delhi's equivalent series, and present a policy
transferability assessment as a styled Pandas DataFrame mapping Beijing's interventions to
their Delhi analogues.
