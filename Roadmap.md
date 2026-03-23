## Short term

- Review functioning of package with static models and make `EventStudyPlot()` work with them.
- Create an independent function to check status of the panel (including unit tests) to replace [this code](https://github.com/JMSLab/eventstudyr/blob/51ce2dc04dd84975508577f82ecfebfd62c4eb15/R/EventStudy.R#L165-L195) in `EventStudy`. See related comment [here](https://github.com/JMSLab/eventstudyr/issues/31#issuecomment-1532066993).
- Clean up `EventStudyOLS` and `EventStudyFHS`. In each `if` we currently declare the entire estimation, whereas it'd be more efficient to go over ifs on top of the script and declare estimation once at the bottom. See related comment [here](https://github.com/JMSLab/eventstudyr/issues/31#issuecomment-1532066993).
- Re-check [comparison of SEs to `xtevent`](https://github.com/JMSLab/eventstudyr/issues/19#issuecomment-1434579751)
- Re-check behavior of EventStudy when only one unit has enough time-periods to estimate all event study coefficients. See [here](https://github.com/JMSLab/eventstudyr/commit/29b3cf1bc824a88432103eceacae917a62cef513#r104049685).
- Consider making `PrepareModelFormula()` return a string, and transforming that string into a formula before estimation. See [this thread](https://github.com/JMSLab/eventstudyr/commit/e11ad65da7201ad95d13f0f9deb4b69686588599#r101820782).

## Someday

### Methods

- How to define smoothest path with [multiple normalizations](https://github.com/JMSLab/eventstudyr/pull/18#discussion_r1101916720)

### Code

- Add support for S3 methods like `summary` and `plot` per [this](https://github.com/JMSLab/eventstudyr/issues/42#issuecomment-3191553109) comment.
- Allow arbitrary types for the time variable in the panel dataset by allowing the user to optionally request that the package create a masked time variable that consists of increasing integer values. For more context, see discussion [here](https://github.com/JMSLab/eventstudyr/pull/38#discussion_r1194150997).
- Add a function to produce a latex table or show in an example how to use existing packages to do so.
- Consider allowing alternatives to `estimatr` package, such as `fixest`
- Consider checking and displaying our [code coverage](https://github.com/JMSLab/eventstudyr/issues/15)
- Consider using [renv](https://rstudio.github.io/renv/articles/renv.html) for [managing and shipping](https://github.com/JMSLab/eventstudyr/issues/14) the R packages used in `eventstudyr`
- Consider renaming the function `PreparePlottingData()` to something that better describes its functionality. It prepares the event-time labels, so perhaps the name `PrepareEventTimeLabels()`
- Consider the [lifecycle](https://lifecycle.r-lib.org/) package for if/when we release newer versions of our exported functions

### Resources
- Create a website for the package using the `R` package [pkgdown](https://pkgdown.r-lib.org/articles/pkgdown.html) since it says "you'll get a decent website without any additional work" and you can "get a basic website up and running in just a couple of minutes"

### Submit to Journals
- [The R Journal](https://journal.r-project.org/)
- [Journal of Statistical Software](http://jstatsoft.org/)
- [Journal of Open Source Software](https://joss.theoj.org/)
