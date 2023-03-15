## Short term

### Before going to CRAN
- Requiring [R>=3.5.0](https://github.com/JMSLab/eventstudyr/pull/12#issuecomment-1333959270)
- Add [authors/maintainers](https://github.com/JMSLab/eventstudyr/pull/18#discussion_r1099254621)
- Consider requiring [roxygen2>=7.2.3](https://github.com/JMSLab/eventstudyr/pull/18#issuecomment-1428311265)
- Open [R Packages](https://r-pkgs.org/) and search for "Submitting to CRAN" and go through all results to confirm we have addressed all CRAN submission prerequisites
- Read the [chapter](https://r-pkgs.org/release.html) on Releasing to CRAN

### After going live
- Update actions workflow to @v2 and [debug issues](https://github.com/JMSLab/eventstudyr/pull/12#issuecomment-1362024237)
- Re-check [comparison of SEs to `xtevent`](https://github.com/JMSLab/eventstudyr/issues/19#issuecomment-1434579751)
- Re-check behavior of EventStudy when only one unit has enough time-periods to estimate all event study coefficients. See [here](https://github.com/JMSLab/eventstudyr/commit/29b3cf1bc824a88432103eceacae917a62cef513#r104049685).
- Improve handling of static models in `EventStudy()`. See [this thread](https://github.com/JMSLab/eventstudyr/commit/d7cfd01e6d1dc43a2b8344f54bd10d632b3402e5#r103755730).
- Make `EventStudyPlot()` work for static models.
- Consider making `PrepareModelFormula()` return a string, and transforming that string into a formula before estimation. See [this thread](https://github.com/JMSLab/eventstudyr/commit/e11ad65da7201ad95d13f0f9deb4b69686588599#r101820782).
- Make `GetFirstDifferences()`, `PrepareLags()`, and `PrepareLeads()` robust to missing values of timevar. See [here](https://github.com/JMSLab/eventstudyr/pull/24#discussion_r1135987509).

## Someday

### Documentation

- Update design document to include estimation of a static model.

### Methods

- How to define smoothest path with [multiple normalizations](https://github.com/JMSLab/eventstudyr/pull/18#discussion_r1101916720)

### Code

- Add a function to produce a latex table or show in an example how to use existing packages to do so.
- Consider allowing alternatives to `estimatr` package, such as `fixest`
- Consider checking and displaying our [code coverage](https://github.com/JMSLab/eventstudyr/issues/15)
- Consider using [renv](https://rstudio.github.io/renv/articles/renv.html) for [managing and shipping](https://github.com/JMSLab/eventstudyr/issues/14) the R packages used in `eventstudyr`
- Consider updating the output of `EventStudy` to avoid positional references [everywhere](https://github.com/JMSLab/eventstudyr/issues/17#issuecomment-1460897417)
- Consider renaming the function `PreparePlottingData()` to something that better describes its functionality. It prepares the event-time labels, so perhaps the name `PrepareEventTimeLabels()`
- Consider the [lifecycle](https://lifecycle.r-lib.org/) package for if/when we release newer versions of our exported functions

### Resources
- Create a website for the package using the `R` package [pkgdown](https://pkgdown.r-lib.org/articles/pkgdown.html) since it says "you'll get a decent website without any additional work" and you can "get a basic website up and running in just a couple of minutes"

