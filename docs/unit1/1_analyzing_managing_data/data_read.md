
#  Reading: Analyzing & Managing Data

---

In Excel, there are many ways to analyze and display data. For this topic, you will focus on Conditional Formatting, Filtering Data, Excel Tables, and working with Functions. These are all important tools to know when working with data in Excel. They will help you to better understand your data and make it easier to read and analyze. In this reading, you will learn what these tools are and how to use them.

First, download the pre-class assignment by clicking this link: [Pre-Analyzing-&-Managing-Data.xlsx](Pre-Analyzing-%26-Managing-Data.xlsx).  The workbook is a modified version of one from this website [Filtering and Sorting Data](https://edu.gcfglobal.org/en/googlespreadsheets/sorting-and-filtering-data/1/){:target="_blank"}. Make sure to save it in the folder you created for this class. You will make changes to this workbook **throughout** the reading. Do not skip sections even if you think you know what you're doing. You might miss instructions for your assignment. Make sure to save your progress.

Open the excel file now and look over it. What kind of data does it contain? Knowing what data you're dealing with makes it much easier to work with. 

<details markdown="1">
<summary><b>Hint: What does the Excel file hold?</b></summary>

The excel file looks to be a record of who checked out what equipment, when, and for how long. 
</details>



---

## Conditional Formatting

Conditional formatting is a feature in Excel that allows you to format cells based on the content of the cell or of other cells. This can be useful when you want to highlight certain data points or make your data easier to read.

There are countless applications for conditional formatting in Excel. Some common uses include:
- Highlighting cells that contain certain values, text, dates, or numbers
- Highlighting cells that are above or below a certain value
- Highlighting cells that contain duplicate values
- Highlighting cells that are blank or contain errors
- Putting icons next to cells that meet certain criteria
- Data bars to show the relative size of values in a range
- Color scales to show the relative size of values in a range

To apply conditional formatting to your data in Excel, follow the five general steps:

1. Select a range of cells
2. In the ribbon, go to **Home -> Styles -> Conditional Formatting**
3. Select the desired rule
4. Fill out the dialog box that pops up
5. click `OK`

We will now go into more detail about each of these five steps. Make sure you have the pre-class assignment open so you can follow along.

**1. Select a range of cells.** These are the cells that will be formatted. This can be a single cell, a row, a column, or a range of cells. In your pre-class assignment, select cells B2 through B30. You select cells by clicking and dragging from the first cell to the last cell. The letters and numbers refer to the column names and row numbers along the sides of the spreadsheet.

![CondFormat1.png](images/selecting_cells.png)

!!! note "Cell Ranges"
    In Excel, cell ranges are written with a colon, like this: `B2:B30`. We encourage students to type their own work more than copying and pasting, so this textbook may give cell ranges as `B2 through B30` or as `B2:B30` depending on circumstances.

**2. In the ribbon, go to Home -> Styles -> Conditional Formatting.** The screenshot below shows where to find the Home tab and the Conditional Formatting button in the styles section. Please note that this screenshot was taken when excel was taking up only part of the screen. If you are working on a larger screen, or have excel shown in full-screen, the ribbon may look a little different.

Clicking `Conditional Formatting` will open a drop-down menu with various options.

![conditional_formatting_button.png](images/conditional_formatting_button.png) 

**3. Select the desired rule.** There are several options to choose from including Highlight Cells Rules, Top/Bottom Rules, Data Bars, Color Scales, and Icon Sets. These are the most commonly used rules which is why they each have a dedicated button. Can you guess what each rule does? If one of the rules doesn't make sense to you, click on it and try playing around with it.

At the bottom of the drop down are three final options: New Rule, Clear Rules, and Manage Rules. New Rule will let you make a custom rule from scratch without having to undo default settings in the previous options. Clear Rules will remove all conditional formatting from the selected cells. Manage Rules will open a dialog box showing all the formatting rules currently applied to the selected cells. 

![CondFormat3.png](../2_lookup_match_if/images/CondFormat3.png)

In your pre-class assignment, we want to highlight all the cells that contain `Camera`. Make sure cells B2:B30 are selected. Click the `Highlight Cells Rules` option, then the `Text That Contains` option. A dialog box should appear.

![CondFormat4.png](../2_lookup_match_if/images/CondFormat4.png)

**4. Fill out the dialog box that pops up.** dialog boxes are the little windows that pop up after clicking on a rule. Whenever one pops up, make sure to look over it carefully and provide the information it asks for. Sometimes, selecting an option in one dialog box will create a second dialog box asking for more information.

The dialog box in your assignment should be titled `Text That Contains` just like the rule we selected. The first textbox is where we enter the text we are looking for. In this example, we are looking for the text `Camera`. The second input in the dialog box is a drop down menu with formatting options. You can use a preset format or select **Custom Format**. 

![CondFormat6.png](images/formatting_options.png)

If you select the Custom Format option, a Custom Format dialog box will appear. This dialog box gives you more control of the formatting. There are tabs to control number formats as well as fonts, borders, and fill formats. 

In your assignment, select **Custom Format**. Set the font color to automatic and set the fill color to red. 

![CondFormat7.png](../2_lookup_match_if/images/CondFormat7.png)

**5. Click `OK`.** If you do not click `OK` on all the dialog boxes, your choices may not be saved. Once you have clicked `OK` on all the dialog boxes, the conditional formatting will be applied. Your assignment should resemble the screenshot below.

![CondFormat8.png](images/successful_formatting.png)

### Formatting Multiple Cells At Once

It is possible to highlight multiple cells at once using a single conditional formatting rule. We will walk through another example in your worksheet. In this example, we want to highlight any row where a piece of equipment was checked out for longer than a week. We will follow the same five general rules as before:

1. Select a range of cells
2. In the ribbon, go to **Home -> Styles -> Conditional Formatting**
3. Select the desired rule
4. Fill out the dialog box that pops up
5. click `OK`

**1. Select a range of cells.** This time, we will select multiple columns as well as multiple rows. Select cells A2:F30, as shown in the screenshot below.

![select_cols_and_rows.png](images/select_cols_and_rows.png)

**2. Go to Home -> Styles -> Conditional Formatting.** 

**3. Select the desired rule.** This time, we will select `New Rule` from the dropdown menu. A dialog box will appear.

![new_rule.png](images/new_rule.png)

**4. Fill out the dialog box that pops up.** This dialog box is more complicated than the one's we've shown before, so we'll walk through it slowly. At the top, is a list of rule types. At the bottom is the rule description and formatting option. 

Click through each rule type. Notice how the rule description changes based on the rule type. 

Remember, in this example, we want to highlight the entire row if the Days Checked Out column, column F, is greater seven days. 

Select the final rule type, "Use a formula to determine which cells to format". This rule name is poorly worded. We have already determined which cells will be formatted by selecting the cells in a previous step. We are actually setting a formula to determine _when_ those selected cells will be formatted.

In the rule description, enter the formula as shown in the screenshot below. Any formula in Excel must start with an equals sign, so that is the first character in the formula. We are referencing F2 since the Days Checked Out data is in column F and the first row of our selected data is in row 2. We use the dollar sign before the `F` to let Excel know that we do not want to switch columns. We do _not_ include the dollar sign before the `2` so Excel knows it can automatically change the row number to match whatever row the data is on. The rest of the equation checks if the value in the F column is greater than 7.

If you ever have issues trying to write an equation, try searching online for a solution or reaching out to the TAs via Teams.

Now, click the `Format` button. Set the fill to yellow and leave everything else alone. 

![new_rule_dialog.png](images/new_rule_dialog.png)

**5. Click `OK` on all the dialog boxes.** Remember, clicking `OK` is the only way to make sure your conditional formatting rule is saved. Once your done, your worksheet should now look similar to the screenshot below.

![over_7_days.png](images/over_7_days.png)

### Other Facts About Conditional Formatting

You can add multiple conditional formatting rules to the same range. The Conditional Formatting Rules Manager lists the rules in priority order, with higher rules taking precedence when formats conflict. Lower rules may still add nonconflicting formatting unless **Stop If True** is selected for a higher rule. For example, you can see that the yellow highlight overrides the red highlight in your workbook.

You can edit, delete, or reorder rules in the Rules Manager. You can open the Rules Manager dialog box by selecting **Home -> Styles -> Conditional Formatting -> Manage Rules**. 

Conditional formatting rules can also be copied to other cells. Select the cells with the conditional formatting, copy them, and then use **Paste Special -> Formats** on the destination cells.

To see more examples of conditional formatting and the different options available, check out this link from 
W3Schools: [Conditional Formatting](https://www.w3schools.com/excel/excel_conditional_formatting.php){:target="_blank"}

### Practice on Your Own

* Manage the formatting rules so highlighting `Camera` in red is the top priority.
* Using conditional formatting, highlight any ID numbers between 1000 and 2500. Set the background to orange and the text to black.

Remember to save your work.

<details markdown="1">
<summary><b>Hint: Managing Rules</b></summary>

Remember how to find the Rules Manager dialog box: **Home -> Styles -> Conditional Formatting -> Manage Rules**.

Make sure you show formatting rules for `This Worksheet` and not just the `Current Selection`.

Make sure you look at every button and try clicking on the different rules. 

</details>

<details markdown="1">
<summary><b>Hint: ID Numbers</b></summary>

Remember the general steps for conditional formatting:

1. Select the range of cells
2. In the ribbon, go to Home -> Styles -> Conditional Formatting
3. Select the desired rule (in this case, try **Highlight Cell Rules -> Between**)
4. Fill out the dialog boxes
5. click `OK`

It is okay to search for additional tutorials online. Excel is a well-known program and there are plenty tutorials explaining how to use it. You are also welcome to reach out to the TA's via Teams.

</details>

---

## Filtering and Sorting Data

Filtering data is a feature in Excel that allows you to show only the data that meets certain criteria. This can be useful when you have a large data set and only want to focus on a specific section of it. This differs from conditional formatting. Conditional formatting changes the visual aspect of the data, but cannot hide the cells. Filtering allows you to hide cells with out deleting or moving any data. Removing the filters will immediately show all the data again.

Sorting data is a feature in Excel that allows you to automatically move data around and is temporary. Once you remove any sorting, the data will go back to it's original location.

To set up filtering in Excel, follow these general steps:

1. Select a range of cells.
2. Click **Data -> Sort & Filter -> Filter** to activate filters.
3. Click the filter button in the header row.
4. Fill out the dialog box.
5. Click `OK`.

We will walk through an example using your pre-class workbook.

**1. Select a range of cells.** Include the header row (i.e. the name of each column) and and all the related columns. If you select only one cell within a contiguous data range, Excel can usually detect the surrounding data, but it's safer to manually select the data. For particularly large datasets, you can select the entire column rather than scrolling down to the last row. To select entire columns, hover the mouse over the column letter, then click and drag to select the columns. 

In your workbook, only select the range A1:F30. Make sure to include the headers in row one.

**2. Click Data -> Sort&Filter -> Filter.** The filtering tool is so popular that Microsoft has provided multiple ways to activate it. In the screenshot below, we have shown one method to activate the filters via **Data -> Sort&Filter -> Filter**. You can also activate the filters by going through **Home -> Editing -> Sort&Filter -> Filter**. Keyboard shortcuts are available for Windows and Mac for the desktop version of Excel. 

Windows: **Ctrl + Shift + L**
<br>Mac: **Command + Shift + F** _or_ **Ctrl + Shift + L**

Notice that activating the filters does _not_ open a dialog box. Instead, activating the filters adds little boxes with arrows pointing down in each cell of the header row. We'll explain these little boxes in the next step.

!!! note "Ribbon Size"
    The size and layout of the excel ribbon changes depending on the how much space Excel is taking up on your screen. Throughout Unit 1, we will show various ribbon layouts, but the menu paths will stay the same.

![filter_button.png](images/filter_button.png)

**3. Click the filter button in the header row.** Once you have activated the filters, you'll see little boxes appear on the right side of every cell in the header row. Clicking on one of these little boxes will open a menu with various options for filtering and sorting the data in that specific column. 



![filter_menu.png](images/filter_menu.png)

**4. Fill out the dialog box.** Once the filter menu appears, **Read through** all the options and hover your mouse over each one to see their submenus. You need to be vaguely aware of what filters are available. In a real-world application, just knowing that a feature exists can be enough to start searching online to remind yourself how to use it.

In the filter menu, notice the list of names with all the check boxes next to them. In your workbook, uncheck `(Select All)` at the top of the list then check the name `Jay Peralta`. 

!!! note "Sorting Options"
    Excel will automatically try to recognize the type of data in a column and will change the sorting options at the top of the filter menu accordingly. Dates can be sorted by oldest or most recent. Numbers can be sorted by largest or smallest. Text can be sorted in alphabetical or reverse alphabetical order.

**5. Click `OK`.** Once you click `OK` at the bottom of the filter menu, you're workbook should look similar to the screenshot below. Obviously, only items checked out by Jay Peralta are shown, but there are a couple other changes you should notice. 

First, the filter button in the header changed from a down arrow to a funnel icon. If the filter button ever shows something other than the default downwards triangle, then you know that some kind of filter or sorting is being applied to the data. 

Second, the row numbers changed color and skip some numbers. This is another indicator that a filter is active. It also assures you that data has not been deleted, only hidden. 

![filtered_data.png](images/filtered_data.png)

!!! note "Always check for filters"
    When you first open a workbook someone has shared with you, check if any filters are active. It's easy to see just by looking at the headers if filters are even available and if any are currently in use. You don't want to start a project thinking there's only a few items in a table when there might actually be hundreds or thousands.

### Additional Facts About Filtering

To remove a filter from one column, click its filter button and select **Clear Filter From [Column Name]**. This will show all values for that column while retaining filters on other columns. To clear all active filters, go to the **Data** tab and select **Clear** from the Sort & Filter group.

In your workbook, clear the filter in the `Checked Out By` column. Your workbook should go back to what it was before. 

![clearing_filters.png](images/clearing_filters.png)

Filters can be applied to multiple columns at the same time. These filters are **additive**: each additional filter further reduces the visible records. You can also use **Custom Filter** to combine multiple criteria within a column. 

For more help on creating custom filters, check out: [Filter by using advanced criteria](https://support.microsoft.com/en-us/office/filter-by-using-advanced-criteria-4c9222fe-8529-4cd7-a898-3f16abdff32b){:target="_blank"}

For more general help on filtering data in Excel, check out the following websites: [Filter data in a range or table](https://support.microsoft.com/en-us/office/filter-data-in-a-range-or-table-01832226-31b5-4568-8806-38c37dcc180e){:target="_blank"} and [Excel Filters by W3Schools](https://www.w3schools.com/excel/excel_filter.php){:target="_blank"}

### Practice on Your Own

- **Sort** the spreadsheet by the **Checked Out** date from most recent to the oldest.
- **Filter** the **Days Checked Out** column to show only values of 5 or greater **without using the checkboxes**.

<details markdown="1">
<summary><b>Hint: Sorting</b></summary>

The sorting options can be found in the menu that pops up when you click the filter button in the header. 

Click the filter button at the top of the `Checked Out` column in column D, read the options, and click whichever one sorts the data from recent to oldest.

</details>

<details markdown="1">
<summary><b>Hint: Filtering</b></summary>

In the filter menu that pops up after clicking on the filter button in the header, there is a `Number Filters` option. Click the `Numbers Filters` option and another menu will appear.

Read through that menu and click the one best suits the assignment.

</details>

Once you're done, your workbook should look similar to the screenshot below.

![sorted_and_filtered.png](images/sorted_and_filtered.png)


---

## Using Excel Tables

An Excel **Table** is a range of related data that Excel manages as a single object. Although any organized group of cells may look like a table, an Excel Table includes **additional tools** for sorting, filtering, formatting, adding data, and working with formulas.

Tables are especially useful when a data set will change over time. When you add new rows or columns next to a Table, Excel can automatically expand the Table to include the new data.

Some benefits of using an Excel Table include:

- Filter and sort buttons are automatically added to each column header.
- Alternating row colors, called **banded rows**, make large data sets easier to read.
- Table formatting automatically extends to new rows and columns.
- A formula entered in one cell of a Table column can automatically fill the entire column.
- Columns can be referenced by name instead of only by cell addresses.
- An optional **Total Row** can calculate sums, averages, counts, minimums, and maximums.
- Filters, formulas, and totals automatically adjust as the Table grows.

### Creating a Table

To convert a range of data into an Excel Table, follow these steps:

1. Select a range of cells.
2. Select a table style: **Home -> Styles -> Format as Table -> [pick an option]**
3. Fill out the dialog box.
4. Select `OK`.

!!! note "A Familiar Pattern"
    By now, you should have noticed that the general steps for many things in excel are very similar. Select a cell, click a button, pick an option, click `OK`. If you don't know how to do something, there's a good chance you can figure it out on your own just by clicking through the menus and trying things out. And remember, there are countless online tutorials if you need help with something specific.

In your workbook, we'll make the data we've been working with so far into a table.

**1. Select a range of cells.** Select A1:F30 or any one of the cells inside that range. Excel will automatically detect the surrounding data, and suggest a full range. We will double check that Excel is using the correct range in a later step.

**2. Select a table style**. Go to **Home -> Styles -> Format as Table**. A drop down menu of several default table styles will appear. At the bottom of the menu are two additional options for `New Table Style` and `New PivotTable Style`. The `New Table Style` option lets you make a custom option that you can save for later. We will learn what a PivotTable is in a later chapter.

In your workbook, we'll select `Blue, Table Style Medium  2`. It's under the `Medium` table styles, second column from the left, top row. If you hover your mouse over the options and wait a moment, a little tooltip will show the name of the style. The screenshot below shows where the style is located.

![table style menu](images/table_styles.png)

**3. Fill out the dialog box.** Once you click on a style, a dialog box will appear. It should look similar to the screenshot below. This dialog box lets us A) double check that Excel is using the correct range of cells, B) name the table (make sure to _not_ use any spaces or you will get an error) and C) let excel know that we already have a header. If we uncheck the `My table has headers` box, then Excel will create default headers for us with names like `column 1` and `column 2`. 

In your workbook, confirm that we are using the cells A1 through F30. Name your table as shown in the screenshot. 

![Creating Table dialog box](images/create_a_table.png)

**4. Click `OK`.** As always, make sure to click `OK` on a dialog box to make sure your choices are saved and take effect.

If you did everything correctly, you're table should look similar to the screenshot below.

![Finished table](images/finished_table.png)

!!! note "It Doesn't Look That Different"
    If you think nothing changed, you're almost right. The table already had some formatting and we have already added the filters. The biggest change in this example is now every other row is white and every other row is light blue. Since we highlighted entire rows in yellow, the alternating colors aren't that helpful in this particular example. If we making this sheet from scratch rather than as a teaching aid, we'd probably turn our data into a table **much earlier** in the process.

### The Table Design Tab

When you select a cell inside a Table, Excel displays the **Table Design** tab. On a Mac, this tab may be labeled **Table**. From this tab, you can:

- Change the Table style
- Turn banded rows or columns on or off
- Show or hide the filter buttons
- Add a Total Row
- Resize the Table
- Give the Table a descriptive name

Excel initially gives Tables names such as `Table1`. Giving a Table a meaningful name, such as `Equipment_Checkout`, makes it easier to identify and use later.

### Using the Total Row

A total row is a common need in tables, and Excel's automatic total row can do more than just addition. 

To add a total row, select a cell in the Table and then select **Table Design -> Table Style Options -> Total Row**. A new row will appear at the bottom of the Table. If you click one of the cells in the new row, a little box with a downward facing triangle will appear to the right of the cell. Click the little box, and a dropdown menu will appear with several possible functions such as `None`, `Average`, `Min`, `Max`, and `Count`. There is also an option to make your own function.

In your workbook, add a total row. Change the cell in the `Days Checked Out` column from `Sum` to `Average`. once you're done, it should look similar to the screenshot below.

![demonstration of the total row](images/total_row.png)

The total row only uses data shown by the filters. This allows you to quickly summarize data. Remove the filter on the `Days Checked Out` column and see how the average changes in the total row. Add the filter back by using the undo button, the keyboard shortcut **ctrl + z**, or manually recreating the number filter.

Tables become even more useful when working with formulas. Instead of referring to a range such as `F2:F30`, a formula can refer to a named Table column, such as `EquipmentCheckout[Days Checked Out]`. These are called **structured references**. You will work with formulas in the next section.

For additional information, see [Create and format tables](https://support.microsoft.com/en-us/excel/get-started/create-and-format-tables){:target="_blank"}, [Overview of Excel tables](https://support.microsoft.com/en-us/excel/overview-of-excel-tables){:target="_blank"}, and [Using structured references with Excel tables](https://support.microsoft.com/en-us/excel/using-structured-references-with-excel-tables){:target="_blank"}.

---

## Filters versus Tables

A Table does not replace filtering. It organizes the data and adds filter controls automatically.

- Use **filters on a normal range** for a quick, temporary review.
- Use an **Excel Table** for a spreadsheet that will continue to be updated or reused. Tables automatically extend formatting and formulas to new rows and support named columns and a Total Row.
- Always include every related column in the filtered range or Table. If a column is left outside, sorting can rearrange the included columns without moving the excluded column. This can cause values from different records to become incorrectly matched.
- Both methods temporarily hide rows that do not meet the selected criteria; neither deletes the data.

**Rule of thumb:** Use a filtered range for a quick check. For an ongoing spreadsheet, an Excel Table is usually the better option.

---

## Working with Functions 

In Excel, functions help users to analyze, manage, and compute data. A function is set up in three parts:

1. The equals sign.
2. The function name.
3. The Argument (i.e. the inputs for the function).

![Screenshot 2025-01-08 221445](https://github.com/user-attachments/assets/76daef2b-be63-4f76-8bcc-cb70ebb098dc)

!!! note "Syntax"
    [Syntax](https://www.merriam-webster.com/dictionary/syntax){:target="_blank"} refers to how words and sentences are structured. Excel functions have a very particular syntax, or structure. Excel functions have a name, and put their arguments inside parenthesis. Typos can lead to functions not working at all or giving you bad results. 

### Common Functions

Throughout this unit, you will learn new and useful functions. For this chapter, you will start with the most common functions for analyzing data:


|      Function       | Syntax              | Purpose                                                                                                                                                |                                  Help Link                                     |
|:-------------------:|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------:|
|         Sum         | =SUM(CellRange)     | Adds all of the arguments together                                                                                                                     |     [SUM](https://www.w3schools.com/excel/excel_sum.php){:target="_blank"}     |
|       Average       | =AVERAGE(CellRange) | Averages arguments together                                                                                                                            | [AVERAGE](https://www.w3schools.com/excel/excel_average.php){:target="_blank"} |
|         Max         | =MAX(CellRange)     | Returns the highest number out of the arguments                                                                                                        |     [MAX](https://www.w3schools.com/excel/excel_max.php){:target="_blank"}     |
|         Min         | =MIN(CellRange)     | Returns the lowest number out of the arguments                                                                                                         |     [MIN](https://www.w3schools.com/excel/excel_min.php){:target="_blank"}     |
| Standard Deviation  | =STDEV(CellRange)   | Returns the sample standard deviation of the arguments. Use `STDEV` for the activities and homework in this topic.                                    | [STDEV](https://support.microsoft.com/en-us/excel/functions/stdev-function){:target="_blank"} |
|        Mode         | =MODE(CellRange)    | Returns the most frequently occurring number in the arguments                                                                                         |    [MODE](https://www.w3schools.com/excel/excel_mode.php){:target="_blank"}  |
|       Median        | =MEDIAN(CellRange)  | Returns the median of the arguments                                                                                                                    |  [MEDIAN](https://www.w3schools.com/excel/excel_median.php){:target="_blank"}  |

 
For example, `=MODE(B2:B30)` returns the most common value in cells B2:B30, and `=STDEV(B2:B30)` returns the sample standard deviation of those values.

!!! note "STDEV vs. STDEV.S vs. STDEV.P"
    When you search for a standard deviation function in Excel, `STDEV.S` and `STDEV.P` may appear before `STDEV`. `STDEV.S` is the current function for a sample and produces the same type of result as `STDEV`. `STDEV.P` is used when the supplied data represent the entire population. For the activities and homework in this topic, use `STDEV`.

In your workbook, select cell C34. Notice that cell B34 says `Min`, so we'll put the MIN function in cell C34. Use the cell range F2 through F30. It should look similar to the screenshot below.

![Demo of the min function](images/min_function.png)

Notice two things:

1. The function itself appears in the **formula bar** at the top, but the calculated result shows up in the cells. 
2. The function ignores any active filters on the table, unlike the the Total Row.

For a complete list of functions in Excel, go to **Formulas -> function library -> insert function**, or click the **fx** button to the left of the formula bar. Both brings up the same dialog box which lets you search for functions and review their arguments and descriptions.

### Practice on Your Own

- Fill in the rest of the **Days Checked Out Statistics** area in rows 35-38 using the values in the `Days Checked Out` column. Use `STDEV` for standard deviation.

When you`re done, your worksheet should look similar to the screenshot below.

![Screenshot of the completed workbook](images/completed_stats.png)


<details markdown="1">
<summary><b>Hint: What functions to use</b></summary>
  
For the remaining statistics in cells C35:C38, use the following functions:

1. MAX()
2. AVERAGE()
3. MEDIAN()
4. STDEV()

Remember to read the spreadsheet. Make sure the function you're using aligns with the name found in cells B34:B38.

</details>

---
## Naming a Cell

A named cell gives a cell reference a meaningful name that can be used in formulas. Instead of having to refer to a cell as `$C$34`, we can name it something like `min_value`  and use that name inside of formulas. Named cells make formulas easier to read and act as fixed references by default.

To name a cell:

1. Select the cell you want to name.
2. Click the **Name Box** to the left of the formula bar.
3. Type a name without spaces, such as `min_value`, and press **Enter**.
4. Use the name in a formula. 

In your workbook, name the cell C34 `min_value`. It should look similar to the screenshot below.

![Example of a named cell](images/named_cell.png)


---
## Freezing Rows/Columns

When working with large data sets in Excel, it can be helpful to freeze certain rows or columns so that they remain visible while you scroll through the rest of the data. This is especially useful for keeping headers or labels in view while you work with the data.

Use the option that matches what you want to keep visible:

- To freeze only the top row, select **View > Freeze Panes > Freeze Top Row**.
- To freeze only the first column, select **View > Freeze Panes > Freeze First Column**.
- To freeze rows and columns, select the cell immediately below the rows and immediately to the right of the columns you want to keep visible. Select **View > Freeze Panes > Freeze Panes**. 

Excel displays a boundary between the frozen and scrolling areas. 

To remove the frozen panes, select **View > Freeze Panes > Unfreeze Panes**.

In your workbook, select cell C2, and select the `Freeze Panes` option. Scroll around your workbook to see how freezing the panes works. Unfreeze the panes, select cell D9, and scroll around again.

For more information, see [Freeze panes to lock rows and columns](https://support.microsoft.com/en-us/excel/get-started/freeze-panes-to-lock-rows-and-columns){:target="_blank"}.


---

## Turning in/Rubric

**_REMINDER_** - For this class, **you will upload your Excel file directly to Canvas**. Make sure the file you upload is for the correct assignment and contains your finished work.

1. Make sure your work is saved, then close the workbook so that all of your changes are written to the file.
2. Go to the assignment in Canvas and upload your `.xlsx` file as an attachment.
3. Double-check that the file you uploaded is the one that contains your completed work.

**Rubric:**

|                      Item                      | Points Possible |
|:----------------------------------------------:|:---------------:|
| Part 1 - Reading exercise, due before class: every exercise completed or attempted | 80 |
| Part 2 - In-class quiz at the start of class | 20 |
| <div style="text-align: right">**Total**</div> |        100      |

---

The following is not a part of the rubric, but specifies how you can lose points. For example: if you fail to upload your file correctly.

| **Reasons for Points Lost** |    **Amount**     |  
|:---------------------------:|:-----------------:|
|  File uploaded incorrectly  |       -10%        |
