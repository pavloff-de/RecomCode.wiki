# Project overview
This project develops a plugin for Jetbrains IDEA/Pycharm for facilitating data science scripting via code fragment recommendations. 

## Major features are:
* Adaptation of suggested code fragments to the current variables of the edited code, and to the actual data processed by this code (e.g. column names in dataframes)
* Multimodal specification of user intention by user's natural language queries, and user hints via marking parts of the data
* Support for code fragment groups for common libraries and frameworks (e.g. Pandas), as well as own code fragments in Python. (As of November 2018, only fragements for Pandas are provided.)

## Architecture
The current implementation of RecomCode (in Java) is split into two parts, following the client-server architecture: 
* The "back-end" (or server) part  implements management of code fragments and computing the recommendations based on user inputs and currently processed data (Java packages under /src/de/pavloff/pycharm/core/).  This part is independent of the IDE.
* The "front-end" (or client) part  handles user interaction in the IDE, and provides two panels: one for displaying suggested code fragments (recommender panel),  and another panel which displays currently  processed data and allows marking of this data (varviewer). This part is tightly integrated with the Intellij IDE environment.

Both parts (front-end and back-end) can run independently in separate processes,  and communicate via Google's gRPC (see https://grpc.io/), allowing them to be implemented in different programming languages.

## Screenshots (November 2018)
The following screenshots show examples of editing a script in an Intellij IDE on a flight data set.

**Code for dropping multiple columns suggested when multiple columns are selected in the variable viewer:**

![Code for dropping multiple columns suggested when multiple columns are selected in the variable viewer.](https://github.com/pavloff-de/RecomCode/blob/master/docs/screenshots/screenshot-drop-multiple-cols-nov-2018.png?raw=true)


**Code for creating a new dataframe suggested when a column is selected:**

![Code for creating a new dataframe suggested when a column is selected.](https://raw.githubusercontent.com/pavloff-de/RecomCode/master/docs/screenshots/screenshot-select-columns-nov-2018.png)