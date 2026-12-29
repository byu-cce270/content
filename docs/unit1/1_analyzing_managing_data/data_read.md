#  Reading: Analyzing & Managing Data

---

In Excel, there are many ways to analyze and display data. For this topic, you will focus on Conditional Formatting, Filtering Data, Excel Tables, and working with Functions. These are all important tools to know when working with data in Excel. They will help you to better understand your data and make it easier to read and analyze. In this reading, you will learn what these tools are and how to use them.

First, download the pre-class assignment by clicking this link: [Pre-Analyzing-&-Managing-Data.xlsx](Pre-Analyzing-%26-Managing-Data.xlsx).  Make sure to save it in the folder you created for this class. You will practice what you read in this file. Save your changes as you go. 

Open the excel file now and look over it. What kind of data does it contain? Knowing what data you're dealing with makes it much easier to work with. 

<details markdown="1">
<summary><b>Hint: What does the Excel file hold?</b></summary>

The excel file looks to be a record of who checked out what equipment, when, and for how long. 
</details>

!!! note "Reading Excel instructions"
    A reference such as `A2:F30` means every cell from A2 through F30. A ribbon path such as **Data -> Filter** means select the **Data** tab, then select **Filter**. Review [Cells and Formulas](../../resources/excel_review/basic_excel_review.md) for worksheet and workbook terms, relative and absolute references, and named cells.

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
5. click 'OK'

We will now go into more detail about each of these five steps. Make sure you have the pre-class assignment open so you can follow along.

**1. Select a range of cells.** These are the cells that will be formatted. This can be a single cell, a row, a column, or a range of cells. In your pre-class assignment, select cells B2:B30.

![CondFormat1.png](images/selecting_cells.png)

**2. In the ribbon, go to Home -> Styles -> Conditional Formatting.** The screenshot below shows where to find the Home tab and the Conditional Formatting button in the styles section. Please note that this screenshot was taken when excel was taking up only part of the screen. If you are working on a larger screen, or have excel shown in full-screen, the ribbon may look a little different.

Clicking 'Conditional Formatting' will open a drop-down menu with various options.

![conditional_formatting_button.png](images/conditional_formatting_button.png) 

**3. Select the desired rule.** There are several options to choose from including Highlight Cells Rules, Top/Bottom Rules, Data Bars, Color Scales, and Icon Sets. These are the most commonly used rules which is why they each have a dedicated button. Can you guess what each rule does? If one of the rules doesn't make sense to you, click on it and try playing around with it.

At the bottom of the drop down are three final options: New Rule, Clear Rules, and Manage Rules. New Rule will let you make a custom rule from scratch without having to undue default settings in the previous options. Clear Rules will remove all conditional formatting from the selected cells. Manage Rules will open a dialog box showing all the formatting rules currently applied to the selected cells. 

![CondFormat3.png](../2_lookup_match_if/images/CondFormat3.png)

In your pre-class assignment, we want to highlight all the cells that contain 'Camera'. Make sure cells B2:B30 are selected. Click the 'Highlight Cells Rules' option, than the 'Text That Contains' option. A dialog box should appear.

![CondFormat4.png](../2_lookup_match_if/images/CondFormat4.png)

**4. Fill out the dialog box that pops up.** dialog boxes are the little windows that pop up after clicking on a rule. Whenever one pops up, make sure to look over it carefully and provide the information it asks for. Sometimes, selecting an option in one dialog box will create a second dialog box asking for more information.

The dialog box in your assignment should be titled 'Text That Contains' just like the rule we selected. The first textbox is where we enter the text we are looking for. In this example, we are looking for the text 'Camera'. The second input in the dialog box is a drop down menu with formatting options. You can use a preset format or select **Custom Format**. 

![CondFormat6.png](images/formatting_options.png)

If you select the Custom Format option, a Custom Format dialog box will appear. This dialog box gives you more control of the formatting. There are tabs to control number formats as well as fonts, borders, and fill formats. 

In your assignment, select **Custom Format**. Set the font color to automatic and set the fill color to red. 

![CondFormat7.png](../2_lookup_match_if/images/CondFormat7.png)

**5. Click 'OK'.** If you do not click 'OK' on all the dialog boxes, your choices may not be saved. Once you have clicked 'OK' on all the dialog boxes, the conditional formatting will be applied. Your assignment should resemble the screenshot below.

![CondFormat8.png](images/successful_formatting.png)

### Formatting Multiple Cells At Once

It is possible to highlight multiple cells at once using a single conditional formatting rule. We will walk through another example in your worksheet. In this example, we want to highlight any row where a piece of equipment was checked out for longer than a week. We will follow the same five general rules as before:

1. Select a range of cells
2. In the ribbon, go to **Home -> Styles -> Conditional Formatting**
3. Select the desired rule
4. Fill out the dialog box that pops up
5. click 'OK'

**1. Select a range of cells.** This time, we will select multiple columns as well as multiple rows. Select cells A2:F30, as shown in the screenshot below.

![select_cols_and_rows.png](images/select_cols_and_rows.png)

**2. Go to Home -> Styles -> Conditional Formatting.** 

**3. Select the desired rule.** This time, we will select 'New Rule' from the dropdown menu. A dialog box will appear.

![new_rule.png](images/new_rule.png)

**4. Fill out the dialog box that pops up.** This dialog box is more complicated than the one's we've shown before, so we'll walk through it slowly. At the top, is a list of rule types. At the bottom is the rule description and formatting option. 

Click through each rule type. Notice how the rule description changes based on the rule type. 

Remember, in this example, we want to highlight the entire row if the Days Checked Out column, column F, is greater seven days. 

Select the final rule type, "Use a formula to determine which cells to format". This rule name is poorly worded. We have already determined which cells will be formatted by selecting the cells in a previous step. We are actually setting a formula to determine _when_ those selected cells will be formatted.

In the rule description, enter the formula as shown in the screenshot below. Any formula in Excel must start with an equals sign, so that is the first character in the formula. We are referencing F2 since the Days Checked Out data is in column F and the first row of our selected data is in row 2. We use the dollar sign before the 'F' to let Excel know that we do not want to switch columns. We do _not_ include the dollar sign before the '2' so Excel knows it can automatically change the row number to match whatever row the data is on. The rest of the equation checks if the value in the F column is greater than 7.

If you ever have issues trying to write an equation, try searching online for a solution or reaching out to the TAs via Teams.

Now, click the 'Format' button. Set the fill to yellow and leave everything else alone. 

![new_rule_dialog.png](images/new_rule_dialog.png)

**5. Click 'OK' on all the dialog boxes.** Remember, clicking 'OK' is the only way to make sure your conditional formatting rule is saved. Once your done, your worksheet should now look similar to the screenshot below.

![over_7_days.png](images/over_7_days.png)

### Other Facts About Conditional Formatting

You can add multiple conditional formatting rules to the same range. The Conditional Formatting Rules Manager lists the rules in priority order, with higher rules taking precedence when formats conflict. Lower rules may still add nonconflicting formatting unless **Stop If True** is selected for a higher rule. For example, you can see that the yellow highlight overrides the red highlight in your workbook.

You can edit, delete, or reorder rules in the Rules Manager. You can open the Rules Manager dialog box by selecting **Home -> Styles -> Conditional Formatting -> Manage Rules**. 

Conditional formatting rules can also be copied to other cells. Select the cells with the conditional formatting, copy them, and then use **Paste Special -> Formats** on the destination cells.

To see more examples of conditional formatting and the different options available, check out this link from 
W3Schools: [Conditional Formatting](https://www.w3schools.com/excel/excel_conditional_formatting.php){:target="_blank"}

### Practice Conditional Formatting

* Manage the formatting rules so highlighting 'Camera' in red is the top priority.
* Using conditional formatting, highlight any ID numbers between 1000 and 2500. Set the background to orange and the text to black.

Remember to save your work.

<details markdown="1">
<summary><b>Hint: Managing Rules</b></summary>

Remember how to find Rules Manager dialog box: **Home -> Styles -> Conditional Formatting -> Manage Rules**.

Make sure you show formatting rules for 'This Worksheet' and not just the 'Current Selection'.

Make sure you look at every button and try clicking on the different rules. 

</details>

<details markdown="1">
<summary><b>Hint: ID Numbers</b></summary>

Remember the general steps for conditional formatting:

1. Select the range of cells
2. In the ribbon, go to Home -> Styles -> Conditional Formatting
3. Select the desired rule (in this case, try **Highlight Cell Rules -> Between**)
4. Fill out the dialog boxes
5. click 'OK'

It is okay to search for additional tutorials online. Excel is a well-known program and there are plenty tutorials explaining how to use it. You are also welcome to reach out to the TA's via Teams.

</details>

---

## Filtering Data

Filtering data is a feature in Excel that allows you to show only the data that meets certain criteria. This can be useful when you have a large data set and only want to focus on a specific section of it. This differs from conditional formatting as filtering allows you to change the range of data you see, while conditional formatting changes the visual aspect of the data but does not alter the view range.

To set up filtering in Excel, follow these steps:

1. Select the complete data range, including its header row and every related column. If you select one cell within a contiguous data range, Excel can usually detect the surrounding range, but you should confirm that every related column is included.

![FilData1.png](../2_lookup_match_if/images/FilData1.png)

2. Go to the **Data** tab and select **Filter**. Alternatively, on the **Home** tab, select **Sort & Filter > Filter**. You can also use **Ctrl + Shift + L** in Windows. On a Mac, use **Command + Shift + F** or **Ctrl + Shift + L**.

![FilData2.png](../2_lookup_match_if/images/FilData2.png)
![FilData0.png](../2_lookup_match_if/images/FilData0.png)

3. Excel will add a filter button to each cell in the header row.

![FilData3.png](../2_lookup_match_if/images/FilData3.png)

4. To filter the data, click on the filter icon in the header of the column you want to filter. This will open a drop-down menu with several options for filtering the data.

![FilData4.png](../2_lookup_match_if/images/FilData4.png)

5. There are many ways to filter data, including:
   - Filter by values/number: This allows you to filter the data based on specific values or numbers. For example, if you have a column of numbers and only want to see the rows with values greater than 50, you can filter the data to only show those rows.
   - Filter by color: This allows you to filter the data based on the color of the cells. For example, if you have cells that are highlighted in red, you can filter the data to only show those rows.

![FilData5.png](../2_lookup_match_if/images/FilData5.png)

6. To filter by values, select the "Number Filters" option from the drop-down menu. This will open a sub-menu with several options for filtering the data based on numbers. You can choose to filter by "Equals", "Does Not Equal", "Greater Than", "Less Than", "Between", and more. In this case we will select "Greater Than" and enter the value we want to filter by. This will then open the following dialog box:

![FilData6.png](../2_lookup_match_if/images/FilData6.png)

7. In this dialog box, you can add two conditions to filter by, such as "greater than" and/or "less than". You can also choose to filter by "Top 10" or "Above Average" to show only the top or bottom values in the data set. Once you have selected the conditions you want to filter by, click "OK" to apply the filter.

![FilData7.png](../2_lookup_match_if/images/FilData7.png)

8. After a filter is applied, the rows that do not meet the criteria will be hidden from view. You can tell that a filter is applied by looking at the filter icon in the header of the column. The icon will change to show that a filter is applied. (See the difference between the arrows in the top right of the image below) Also note that the row numbers will also reflect the hidden rows.

![FilData8.png](../2_lookup_match_if/images/FilData8.png)

9. To remove a filter from one column, click its filter button and select **Clear Filter From [Column Name]**. This will show all values for that column while retaining filters on other columns. To clear all active filters, go to the **Data** tab and select **Clear** from the Sort & Filter group.

![FilData9.png](../2_lookup_match_if/images/FilData9.png)

Filters can be applied to multiple columns at the same time. These filters are **additive**: each additional filter further reduces the visible records. For example, filtering the Type column for Camera and the Days Checked Out column for values of 5 or greater displays only rows that meet both conditions. You can also use **Custom Filter** to combine multiple criteria within a column.

For more help on creating custom filters, check out: [Filter by using advanced criteria](https://support.microsoft.com/en-us/office/filter-by-using-advanced-criteria-4c9222fe-8529-4cd7-a898-3f16abdff32b){:target="_blank"}

For more general help on filtering data in Excel, check out the following websites: [Filter data in a range or table](https://support.microsoft.com/en-us/office/filter-data-in-a-range-or-table-01832226-31b5-4568-8806-38c37dcc180e){:target="_blank"} and [Excel Filters by W3Schools](https://www.w3schools.com/excel/excel_filter.php){:target="_blank"}

---

## Using Excel Tables

An Excel **Table** is a range of related data that Excel manages as a single object. Although any organized group of cells may look like a table, an Excel Table includes additional tools for sorting, filtering, formatting, adding data, and working with formulas.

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

1. Select a cell within the data. You can also select the entire data range. For the pre-class workbook, select cells **A1:F30**.

![Select the data for an Excel Table](images/TableData1.png)

2. On the **Home** tab, select **Format as Table**, and then choose a Table style. In Excel for Windows, you can also use the shortcut **Ctrl + T**.

![Choose a style from the Format as Table gallery](images/TableData2.png)

3. Excel will display the **Create Table** dialog box. Confirm that the correct cell range is shown and select **My table has headers**. This prevents Excel from replacing the existing headings with names such as Column1 and Column2.

![Confirm the range and headers in the Create Table dialog box](images/TableData3.png)

4. Select **OK**. Excel will format the data and add filter buttons to the header row.

![A completed Excel Table](images/TableData4.png)

The filter buttons in a Table work the same way as the filters described in the previous section. You can filter by values, numbers, dates, colors, or multiple criteria. Filtering hides rows that do not meet the selected criteria; it does not delete those rows.

### The Table Design Tab

When you select a cell inside a Table, Excel displays the **Table Design** tab. On a Mac, this tab may be labeled **Table**. From this tab, you can:

- Change the Table style
- Turn banded rows or columns on or off
- Show or hide the filter buttons
- Add a Total Row
- Resize the Table
- Give the Table a descriptive name

Excel initially gives Tables names such as `Table1`. Giving a Table a meaningful name, such as `EquipmentCheckout`, makes it easier to identify and use later.

### Using the Total Row

To add a Total Row, select a cell in the Table and then select **Table Design > Total Row**. A new row will appear at the bottom of the Table. Select a cell in that row to choose a calculation such as **Sum**, **Average**, **Count**, **Minimum**, or **Maximum**.

For example, the Total Row can display the average of the **Days Checked Out** column. The result updates when the Table is filtered, allowing you to summarize only the visible records.

![A Table Total Row calculating the average Days Checked Out](images/TableData5.png)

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

![Screenshot 2025-01-08 221445](https://github.com/user-attachments/assets/76daef2b-be63-4f76-8bcc-cb70ebb098dc)

Throughout this unit, you will learn new and useful functions. For this topic, you will focus on the most common functions for analyzing data:


|      Function       | Syntax              | Purpose                                                                                                                                                |                                  Help Link                                     |
|:-------------------:|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------:|
|         Sum         | =SUM(arguments)     | Adds all of the arguments together                                                                                                                     |     [SUM](https://www.w3schools.com/excel/excel_sum.php){:target="_blank"}     |
|       Average       | =AVERAGE(arguments) | Averages arguments together                                                                                                                            | [AVERAGE](https://www.w3schools.com/excel/excel_average.php){:target="_blank"} |
|         Max         | =MAX(arguments)     | Returns the highest number out of the arguments                                                                                                        |     [MAX](https://www.w3schools.com/excel/excel_max.php){:target="_blank"}     |
|         Min         | =MIN(arguments)     | Returns the lowest number out of the arguments                                                                                                         |     [MIN](https://www.w3schools.com/excel/excel_min.php){:target="_blank"}     |
| Standard Deviation  | =STDEV(arguments)   | Returns the sample standard deviation of the arguments. Use `STDEV` for the activities and homework in this topic.                                    | [STDEV](https://support.microsoft.com/en-us/excel/functions/stdev-function){:target="_blank"} |
|        Mode         | =MODE(arguments)    | Returns the most frequently occurring number in the arguments                                                                                         |    [MODE](https://www.w3schools.com/excel/excel_mode.php){:target="_blank"}  |
|       Median        | =MEDIAN(arguments)  | Returns the median of the arguments                                                                                                                    |  [MEDIAN](https://www.w3schools.com/excel/excel_median.php){:target="_blank"}  |

 
For example, `=MODE(B2:B30)` returns the most common value in cells B2:B30, and `=STDEV(B2:B30)` returns the sample standard deviation of those values.

!!! note "Optional: STDEV.S and STDEV.P"
    When you search for a standard deviation function in Excel, `STDEV.S` and `STDEV.P` may appear before `STDEV`. `STDEV.S` is the current function for a sample and produces the same type of result as `STDEV`. `STDEV.P` is used when the supplied data represent the entire population. For the activities and homework in this topic, use `STDEV`.


You can find more functions at W3Schools. You can also find a list of functions in Excel by going to the **Formulas** tab and selecting **Insert Function**, or by selecting the **Insert Function (fx)** button next to the formula bar. The dialog box lets you search for functions and review their arguments and descriptions.

### Naming a Cell

A named cell gives a cell reference a meaningful name that can be used in formulas. Named cells make formulas easier to read and act as fixed references by default.

To name a cell:

1. Select the cell you want to name.
2. Click the **Name Box** to the left of the formula bar.
3. Type a name without spaces, such as `con_fac`, and press **Enter**.
4. Use the name in a formula. For example, `=C4*con_fac` multiplies the value in C4 by the value stored in the named cell.

## Freezing Rows/Columns

When working with large data sets in Excel, it can be helpful to freeze certain rows or columns so that they remain visible while you scroll through the rest of the data. This is especially useful for keeping headers or labels in view while you work with the data.
Use the option that matches what you want to keep visible:

- To freeze the top row, select **View > Freeze Panes > Freeze Top Row**.
- To freeze the first column, select **View > Freeze Panes > Freeze First Column**.
- To freeze custom rows and columns, select the cell immediately below the rows and immediately to the right of the columns you want to keep visible. Then select **View > Freeze Panes > Freeze Panes**. For example, select C3 to freeze rows 1–2 and columns A–B.

Excel displays a thicker boundary between the frozen and scrolling areas. To remove the frozen panes, select **View > Freeze Panes > Unfreeze Panes**.

Freezing rows and columns can be a useful tool when working with large data sets in Excel. It allows you to keep important information in view while you work with the rest of the data. This can be useful for keeping headers or labels visible, making it easier to understand and remember the data you are working with.
For more information, see [Freeze panes to lock rows and columns](https://support.microsoft.com/en-us/excel/get-started/freeze-panes-to-lock-rows-and-columns){:target="_blank"}.

---

## Pre-Class Quiz Challenge

1. First download the starter workbook: [Pre-Analyzing-&-Managing-Data.xlsx](Pre-Analyzing-%26-Managing-Data.xlsx) and save it to the CCE 270 folder you created for this class.
   <br>Before you start, make sure to make a copy of the file.
   <br>The challenge is a modified version of one from this website [Filtering and Sorting Data](https://edu.gcfglobal.org/en/googlespreadsheets/sorting-and-filtering-data/1/){:target="_blank"}. 
2. **Highlight** the cells in **B2:B30** that contain Camera.
   <br> Hint: Use conditional formatting
3. **Highlight** the cells in **A2:A30** that have an ID number between 1000 and 2500.
4. Select cells **A1:F30** and add a **Filter**. 
5. **Sort** the spreadsheet by the **Checked Out** date from most recent to the oldest.
6. **Filter** the **Days Checked Out** column to show only values of 5 or greater.
7. Fill in the **Days Checked Out Statistics** area in rows 34-38 using the **Days Checked Out** values in **F2:F30**. Use `STDEV` for standard deviation.
8. When you're finished, your spreadsheet should look something like this:

![Pre-Analyzing-&-Managing-Data-Challenge-Solution.png](images/Pre-Analyzing-%26-Managing-Data-Challenge-Solution.png)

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
