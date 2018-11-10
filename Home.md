# Project overview
This project develops a plugin for Jetbrains IDEA/Pycharm for facilitating data science scripting via code fragment recommendations. 

## Major features are:
* Adaptation of suggested code fragments to the current variables of the edited code, and to the actual data processed by this code (e.g. column names in dataframes)
* Multimodal specification of user intention by user's natural language queries, and user hints via marking parts of the data
* Support for code fragment groups for common libraries and frameworks (e.g. Pandas), as well as own code fragments in Python. (As of November 2018, only fragements for Pandas are provided.)

## Screenshots (November 2018)
The following screenshots show examples of editing a script in an Intellij IDE on a flight data set.

**Code for dropping multiple columns suggested when multiple columns are selected in the variable viewer:**

![Code for dropping multiple columns suggested when multiple columns are selected in the variable viewer.](https://github.com/pavloff-de/RecomCode/blob/master/docs/screenshots/screenshot-drop-multiple-cols-nov-2018.png?raw=true)


**Code for creating a new dataframe suggested when a column is selected:**

![Code for creating a new dataframe suggested when a column is selected.](https://raw.githubusercontent.com/pavloff-de/RecomCode/master/docs/screenshots/screenshot-select-columns-nov-2018.png)