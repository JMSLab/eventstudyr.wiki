## Short term

### Documentation

- Update design document to include estimation of a static model.

### Before going live
- Update actions workflow to @v2 and [debug issues](https://github.com/JMSLab/eventstudyr/pull/12#issuecomment-1362024237)
- Consider requiring [R>=3.5.0](https://github.com/JMSLab/eventstudyr/pull/12#issuecomment-1333959270)
- Add [authors/maintainers](https://github.com/JMSLab/eventstudyr/pull/18#discussion_r1099254621)
- Consider requiring [roxygen2>=7.2.3](https://github.com/JMSLab/eventstudyr/pull/18#issuecomment-1428311265)
- All functions must document their return value per [here](https://r-pkgs.org/man.html#return-value) for CRAN submission

## Someday

### Methods
- How to define smoothest path with [multiple normalizations](https://github.com/JMSLab/eventstudyr/pull/18#discussion_r1101916720)

### Code

- Consider allowing alternatives to `estimatr` package, such as `fixest`
- Consider checking and displaying our [code coverage](https://github.com/JMSLab/eventstudyr/issues/15)
- Consider using [renv](https://rstudio.github.io/renv/articles/renv.html) for [managing and shipping](https://github.com/JMSLab/eventstudyr/issues/14) the R packages used in `eventstudyr`

