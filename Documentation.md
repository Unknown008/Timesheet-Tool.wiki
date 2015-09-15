### Filling and saving Timesheets
First of all, recording the different times is the first use of the tool. To do that, simply type in the different details and the hours to the relevant columns. The interface looks a lot like the system interface and lines will be automatically added to the table view when previous lines are filled in.

![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/TS%20Snapshot2.png)

Columns can be described as follows:

1. **TT** (TimeType)- Accepts 2 values; either `R` or `O`, defaults to `R`. `R` stands for regular time while `O` stands for overtime.
2. **Type** - Accepts 3 values; any of `C`, `P` or `N`. `C` refers to chargeable, `P` refers to authorised projects and `N` refers to non-chargeable time.
3. **Code** - Accepts a string of numbers with a maximum length of 8 characters.
4. **Act** (Activity code) - Activity code from the main code. No restrictions. Not really required, but for the strictest users out there and for completeness.
5. **Park** - Accepts 2 values: `Y` or `N`. `Y` will indicate that the code is parked; meaning it is not yet opened on the system. Using `Y` will make the time charged to this code available for export through "Tools" > "Parked time".
6. **Description** - Any other details a user might want to add.
7. **S** through **F** - These will hold numbers with 1 decimal place for the hours charged throughout the week. Each column represent one day of the week starting at Saturday.
8. **Total** - This columns adds up all the hours for this particular code. This column is not editable.

Clicking any of the table headers will sort the table in ascending order (or descending order when clicked again).

Sample filled tool:
![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/TS%20Snapshot5.png)

### Checking total time
The top right part of the tool displays the total hours for the week per day, time type and type. This helps a user to see at a glance how much of each type they have and since a user must have 40 hours at regular time and any additional times to overtime, it becomes easier to move hours around so as to hit the 40 regular hours mark easier.

This area updates automatically as and when the tableview area is updated.

![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/TS%20Snapshot3.png)

### Picking the date
The top left part of the tool always displays the date denoting the week's Friday. The tool defaults to the current week, but this can be changed by clicking on it and picking any date (the tool will automatically pick the Friday following the chosen date if the chosen date is not a Friday).

![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/Snapshot4.png)

The buttons '<' and '>' can be clicked for quick navigation between weeks. Be sure you have saved the current displayed week before moving to the next if you made any changes!

Quick date navigation can also be accessed from the "Go to" tab, with the shortcut keys available.

![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/TS%20Snapshot6.png)

### Tools available

![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/Snapshot7.png)

The tools available are as follows:

1. **Save** - Save the current timesheet records
2. **Parked time** - Initiate the process to extract all park times. `start` and `end` are the default values, but these can be changed to dates by clicking in the entry box. `start` should be before `end`, otherwise you will end up with no records extracted. Leaving the defaults will mean extracting all records. Records are extracted to a tab delimited text file.

  ![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/TS%20Snapshot8.png)

3. **Certain code** - Similar to the parked time function above, 'certain code' will run an extract of all the records for a particular code. Again, the records (if any) will be extracted to a tab delimited text file.

  ![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/TS%20Snapshot9.png)

4. **Alarm settings** - The default alarm is set to go off every Friday afternoon at 17:00 local system time and is initially off. Users can change the default popup details like its title and its message, add and delete alarms, and obviously change their settings. An alarm that repeats will ring again next week at the same time if the tool is open. An alarm that does not repeat will be switched off after it rings.

  ![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/TS%20Snapshot10.png)

5. **Shortcuts** - These detail the shortcuts used when recording codes in the table view area. Basically, users can see here what shortcuts are available, set new shortcuts and delete old shortcuts. Default ones include `tr` for the training code and `da` for the data analytics authorised project code (both of which I can never remember hence why these are defaults).

  ![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/TS%20Snapshot11.png)

6. **SQL Query** - This feature allows a user to query the database used to a view and extract any tables they obtain as result.

  ![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/Snapshot12.png)