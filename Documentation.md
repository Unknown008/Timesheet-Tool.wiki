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

Clicking any of the table headers will sort the table in ascending order (or descending order when clicked again).

Sample filled tool:
![TS Snapshot](https://dl.dropboxusercontent.com/u/23298677/Capture1.png)