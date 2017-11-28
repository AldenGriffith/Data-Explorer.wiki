Use this guide when you would add a new variable and would like the user’s choice to persist for a specific dataset when they switch between datasets. 

Example: A user wishes to compare multiple datasets and configures each dataset to display each scatterplot. When switching between data sets, they will not have to reconfigure the graphs to display the line graph, because their selection persists.

### 1. Update Excel File: 
All configuration variables are recorded in the UI objects.xlsx file. When adding a new variable, go to this excel file and find a reasonable place for variable.
Variables are listed in the order that they appear in the code, so find a place for your new variable that matches its location in the code files. 
Additionally, variables are partitioned by their properties within the code. (Ask about this)

### 2. Edit scripts:
There are a number of scripts that need to be updated when adding a new variable:

**startupChoices: default starting choices for whole data explorer**
Set default choices, don’t need to add because this doesn’t have choices. Only edit this file when a new feature is added and the default settings need to be set, or the default settings are being changed.
This file does not need to be edited if the variable does not have choices. 
startupSelections: everything has startup selections, 
Add to list that corresponds with chosen excel sheet category, and set the value of the new variable there.

**selNewData: Has update functions for updating ui objects when switching to a new dataset**
Add new updateNumeric/Text/etc)Input statement, following the protocol set by previous similar variables. 
*When updating checkboxgroup objects*: there are known issues with arguments, so refer to existing copies of checkboxgroup arguments as models. 

**selUpdate: when switching datasets, switching to the setting with the dataset you want to switch to** 
As in selNewData, follow protocol to add the variable setting in the script
If choices are dynamic, choices need to be saved as well as options

**selSave: if you switch to a new dataset**
v$current is always current dataset, this is saved into the list of v$sel beforeswitching to a new one
Save new variable into v$sel so your new varible is saved when switching datasets



