## Short term

### Documentation

- Write project Wiki to detail our workflow. 
- Update design document to include estimation of a static model.

## Workflow

1. Create a function using `usethis::use_r("functionName")`
2. Add `if` statements that perform checks on all of the functions' arguments and throw an appropriate error or warning
3. Use `devtools::load_all()` (`Ctrl + Shift + L` on Windows) to informally test drive the function
4. Write documentation for the function using the language from the [Design Document](https://github.com/JMSLab/eventstudyr/tree/1d620fdb57874b1eb1cc164ab5f933833f86ac66/issue1). Create a working example if the function is going to be user facing (this will also help you to run informal tests more quickly)
5. Recompile function documentation by going to the "Build" pane, clicking "More", and then "Document" (`Ctrl + Shift + D` on Windows) to make sure the documentation is up to date
6. Run `usethis::use_test("functionName")` (should use the same functionName as in step 1). Add tests
7. Run the tests by going to the "Build" pane, clicking "More", and then "Test Package" (`Ctrl + Shift + T` on Windows) to make sure that all of the tests are passing, addressing any warnings and errors
8. Run "Check" (`Ctrl + Shift + E` on Windows) and address any notes, errors, or warnings
9. Commit changes 
10. Push your code **if it is passing all tests**
11. Check [Actions](https://github.com/JMSLab/eventstudyr/actions) to verify that all tests passed. Address any warnings/errors

## Someday

### Code

- Consider allowing alternatives to `estimatr` package, such as `fixest`

