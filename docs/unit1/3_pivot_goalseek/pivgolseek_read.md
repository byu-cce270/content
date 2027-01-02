# Reading: Data Validation, PivotTables, and Goal Seek

---

!!! note "Excel reference refresher"
      Review [Cells and Formulas](../../resources/excel_review/basic_excel_review.md) if you need a reminder about worksheets, ranges, relative and absolute references, or named references. For example, `Data!A1:P1001` means cells `A1` through `P1001` on the **Data** worksheet. Excel may display this as `Data!$A$1:$P$1001`; the dollar signs make the range absolute but do not identify different cells.

## Set Up the Pre-Class Workbook

Here is a link for the pre-class starter workbook: [Pre-Pivot-GoalSeek-DataV.xlsx](Pre-Pivot-GoalSeek-DataV.xlsx). Make sure to save it to the folder you created for the class. Look through it and see what is inside it. The PivotTable and Fishing sheets are mostly empty. We'll explain their purpose later in the chapter.


## Data Validation

As you've seen, Excel can be used to make all sorts of forms and calculators. However, if you put the wrong information into a cell, it can break the functionality of a worksheet. If you misspell an employee's name, filters won't work properly. If you put text where the worksheet is expecting a number, it can cause errors in future calculations. To prevent these kind of errors, we can use a tool in Excel called Data Validation. 

Data validation is a tool in Excel that allows us to control what kind of information is put into a cell and create error messages if the wrong kind of information is used. Data validation has several options ranging from only allowing whole numbers to only accepting one item from a list of choices. We'll explore a couple options in the pre-class workbook. For additional examples, see Microsoft's [Apply data validation to cells](https://support.microsoft.com/en-us/office/apply-data-validation-to-cells-29fecbcc-d1b9-42c1-9d76-eff3ce5f7249){:target="_blank"}.

To add Data Validation, follow the steps below:

1. Select the cells to validate.
2. Select **Data > Data Validation**.
3. On the **Settings** tab, choose the allowed data type and enter the criteria.
4. Optional: use **Input Message** to explain what should be entered.
5. Optional: use **Error Alert** to stop an invalid entry or warn the user about it.
6. Select **OK**.


---

### Data Validation - Dropdown List

Use a dropdown list if a cell should only have one of finite list of choice. A finite list could be anything such as a list of names, objects, or settings options. In your workbook, we'll use a list of dog breeds.

In your workbook, on the sheet `Dogshow`, you will see a table listing names of competing dogs, their breed, and the score from each of three judges. We are going to use data validation to make sure each dog's breed is entered correctly.

Select cells `C6:C23`. Select **Data -> Data Tools -> Data Validation**. A dialog box will appear. See the screenshot below to visualize where all the buttons are. The screenshot was taken when Excel was only taking up half a screen. If you have Excel full screened, the ribbon will look slightly different.

![path to Data Validation](datav_images/datav_path.png)

 In **Data Validation dialog box**, select **List** from the allowable options. Notice how the other options in the dialog box change. Make sure the `Ignore blank` and `in-cell dropdown` options are checked. The source textbox is where you give Excel the list of options. While you can type the options manually, as shown in the screenshot below, it is much easier to select a range of cells with the list of options. 

![datavdropdown.png](datav_images/datavdropdown.png)

Click inside the textbox under `Source`. Then use your mouse to select cells `J5` through `J16`. You can also type the cell range manually, but remember to include the `$` and the `=` at the beginning. Once you're done, it should look similar to the screenshot below. Click `OK`.

![completed dialog box](datav_images/list_dialog_box.png)

We can now fill out each participant's breed. Click each cell in the `Breed` column. A little grey box will appear to the right of the cell with a down arrow inside of it. Click the box and select a breed from the list that appears. Make sure to fill out the entire `Breed` column. Your workbook should look similar to the screenshot below.

![Dropdown list](datav_images/dropdown_list.png)

### Data Validation - Whole Numbers

In your workbook, select the cells where judges can put in their scores, cells `D6:F23`. Select data validation as before (**Data -> Data Tools -> Data Validation**). In the dialog box, click through all the options listed under `Allow:` and watch how the rest of the dialog box changes. Notice that the options for `Whole number`, `Decimal`, `Date`, `Time`, and `Text length` are identical and intuitive. There is a **Data** field that lets you choose options like `greater than`, `between`, or `less than`. There are then one or two more fields to enter the required values.

In your workbook, we will select **Whole number** but know that the steps for the other allowable data types is very similar. Limit the judges' scores to whole numbers `between` 0 and 10.

!!! Note "Custom Data Validation"
      A cell normally has one Data Validation rule. When an input must satisfy several conditions, a **Custom** validation formula can combine them. For example, a custom formula could require a value to be both numeric and positive.

### Practice On Your Own

Finish filling out the `Dogshow` sheet in your workbook by doing the following: 

- Use Data Validation to limit the winners (`C28:C30`) to the participant names found in cells `C6` through `C23`.
- Use the RANDBETWEEN function to generate random judges' scores. Make the scores static just like you did in the previous pre-class assignment.
- Use the SUM function to find each dog's total score.
- Manually select 1st, 2nd, and 3rd place winners and their scores. (you may need to adjust the randomized scores to break any ties)

!!! note "The Sky's the limit"
    There is definitely a way to use the various functions we've covered so far to automatically determine the three winning dogs. Such a formula requires more effort to setup than it's worth and is _not_ required for this assignment. Conditional Formatting, however, will make it easier to find the top 3 dogs and is easy to set up. Conditional Formatting is not required.

<details markdown="1">
<summary><b>Hint: Conditional Formatting</b></summary>

You can use Conditional Formatting to highlight the top three scores. 

Go to **Home -> Styles -> Conditional Formatting -> Top/Bottom Rules -> Top 10 Items**. Fill out the dialog to only highlight the top 3.
</details>

Once done, you're workbook should look similar to the screenshot below.

![Screenshot of a completed Dogshow](datav_images/complete_dogshow.png)


---

## PivotTables

A **PivotTable** is an interactive summary of source data. It can group records, calculate totals or averages, and quickly rearrange a summary without changing the original data.

Before creating a PivotTable, make sure the source data has:

* One header row with a unique, nonblank name for every column
* Consistent data types within each column
* No blank rows or columns inside the source range
* One record per row

The **PivotTable Fields** pane has four areas:

* **Rows:** categories listed vertically
* **Columns:** categories compared horizontally
* **Values:** calculated summaries such as Sum, Count, or Average
* **Filters:** fields used to limit the records included in the summary

The following example uses a regional sales dataset. To follow along, download:
[reg_sales_data.xlsx](reg_sales_data.xlsx)

The dataset contains region, product, sales representative, units sold, and total sales. We will summarize units sold and total sales by region and sales representative.

### Creating the PivotTable

1. Select the source range `A1:F31`.
2. Select **Insert > PivotTable**. Excel displays the following dialog box:

![creatingpivottableexcel.png](pivottable_images/creatingpivottableexcel.png)

3. In this dialog, **Table/Range** identifies the source data. **Location** identifies the upper-left cell where Excel will place the PivotTable; it is not part of the source data.
4. Verify the source range, choose **Existing Worksheet**, select a location on the `summary` worksheet, and select **OK**. The empty PivotTable will look like this:

![emptypivottableexcel.png](pivottable_images/emptypivottableexcel.png)

### Editing the PivotTable

Use the **PivotTable Fields** pane to arrange the summary:

![editingthepivottable.png](pivottable_images/editingthepivottable.png)

5. Drag **Region** to **Rows**.
6. Drag **Sales Rep** below Region in **Rows**.
7. Drag **Units Sold** to **Values**. In the **Values** area, open the field menu and select **Value Field Settings** (if you are on a Mac, click on the small "v" icon). Choose the requested calculation, such as Sum, Count, or Average. For this example, choose **Sum**.
8. Drag **Total Sales** to **Values** and use **Value Field Settings** to confirm that it is also summarized by **Sum**.

The PivotTable should look like this:

![finishedpivottable.png](pivottable_images/finishedpivottable.png)

The PivotTable now shows total units sold and total sales for each sales representative within each region.

!!! Note "Refresh and changing source data"
      After changing source data, use **Refresh** to update the PivotTable. If new records are added outside an ordinary source range, update the PivotTable's data source before refreshing.

!!! Tip "Optional: use an Excel Table"
      This activity uses an ordinary range. You may instead convert the source to an Excel Table with **Ctrl+T**. A Table expands as rows are added, keeps headers and formatting consistent, and makes the PivotTable source easier to maintain. You must still refresh the PivotTable to update its results.

### Additional Readings

Below are some links to additional readings on PivotTables.

* [Introduction Excel PivotTable](https://www.w3schools.com/excel/excel_table_pivot_intro.php){:target="_blank"}
* [Create a PivotTable to Analyze Worksheet Data](https://support.microsoft.com/en-us/office/create-a-pivottable-to-analyze-worksheet-data-a9a84538-bfe9-40a9-a8e9-f99134456576){:target="_blank"}
* [Pivot Tables in Excel](https://www.excel-easy.com/data-analysis/pivot-tables.html){:target="_blank"} (bonus functions of PivotTables)

---

## Goal Seek

**Goal Seek** changes one input cell until a formula cell reaches a specified value. It is useful when you know the required result but need to determine the input that produces it, such as the number of units needed to break even.

### Using Goal Seek

Select **Data > What-If Analysis > Goal Seek**. The dialog box requires three entries:

* **Set Cell:** the cell containing the formula whose result you want to control
* **To Value:** the desired numerical result of that formula
* **By Changing Cell:** one input cell referenced, directly or indirectly, by the formula

Goal Seek changes only one input and returns one solution per run. For equations with more than one valid solution, a different starting value may lead to a different solution.

### Example Problem

A contractor wants to determine the price to charge for a deck so that the project earns a profit of **\$1,250**. The worksheet calculates project cost from materials and labor, then calculates profit from the price charged.

Open Goal Seek and select the profit formula as the **Set Cell**.

![GoalSeekExcel1.png](goalseek_images/GoalSeekExcel1.png)

Enter `1250` as the **To Value**. Select the price cell, `B9`, as the **By Changing Cell**.

![goalseekexredo.png](goalseek_images/goalseekexredo.png)

Select **OK** to run Goal Seek. Excel changes the price until the profit formula is approximately \$1,250.

In this example, Excel returns approximately **\$8,240**. Goal Seek uses numerical approximation, so Excel may display extra decimal places or a very small difference from the target. Round the result to a precision appropriate for the problem.

### How does this work?

Goal Seek repeatedly tests input values until the formula result is sufficiently close to the target. It does not prove that the solution is unique. If an equation has multiple roots, run Goal Seek again with a different starting value and check each result in the original formula.

---

## Pre-Class Quiz Challenge


The `Reg_sales_data` worksheet contains the regional sales dataset used in the PivotTable example above. The workbook also includes the Data Validation and Goal Seek exercises below.

### Part 1: Data Validation

Navigate to the `Dogshow` worksheet and use Data Validation, found on the **Data** tab, to limit:

1. The breed of dogs (`C6:C23`) to the breed list using Source `=$J$5:$J$16`.
2. The judges' scores (`D6:F23`) to whole numbers from 0 through 10.
3. The winners (`C28:C30`) to the participant names using Source `=$B$6:$B$23`.

Fill in the red entry area using allowed breeds and judge scores. Test your validation by trying at least one valid entry and one invalid entry for both a list and a numerical rule. Enter the first total-score formula in `G6`, fill it through `G23`, and then enter the names and scores of the first-, second-, and third-place dogs.

### Part 2: PivotTable

1. Use `Reg_sales_data!A1:F31` as the source. In the **Create PivotTable** dialog, choose **Existing Worksheet** and set the location to `PivotTable!A6`. The source identifies the data to summarize; the location is the upper-left cell of the PivotTable.
2. Place **Sales Rep** and then **Product** in **Rows**.
3. Place **Units Sold** and **Total Sales** in **Values**. Use **Value Field Settings**, as described above, to confirm that both fields are summarized by **Sum**.
4. In the labeled response box above the PivotTable, answer this question: Which sales representative and product combination has the greatest total sales?

### Part 3: Goal Seek

Navigate to the `Fishing` worksheet.

While fly-fishing, you model the path of a jumping fish with the equation:

$y = -(x-2)^2 + 5$

The two roots are the horizontal positions where the fish crosses the water surface. Their difference is the horizontal distance traveled above the water. The parabola's maximum gives the greatest height above the water.

1. Run Goal Seek twice to find both $x$ values that make $y=0$. For each run, use **Set Cell:** `E24` (the $y$ formula), **To Value:** `0`, and **By Changing Cell:** `E25` (the $x$ input).
2. After each run, copy the resulting root into `C28` or `C29` before changing the starting value for the next run.
3. Confirm that the horizontal distance shown in `F32` is the absolute difference between the two roots.
4. Enter the average of the two roots in `E28`. This is the $x$ coordinate of the parabola's axis of symmetry. The worksheet formula in `F33` will calculate the maximum $y$ value.

<details markdown="1">
<summary><b>Hint: starting values for Goal Seek</b></summary>

Try an initial $x$ value of `-1` for one run and `5` for the other. Each result should make the original equation approximately zero.
</details>

---

## Turning in/Rubric

**_REMINDER_** - For this class, **you will upload your Excel file directly to Canvas**. Make sure the file you upload is for the correct assignment and contains your finished work.

1. Make sure your work is saved, then close the workbook so that all of your changes are written to the file.
2. Go to the assignment in Canvas and upload your `.xlsx` file as an attachment.
3. Double-check that the file you uploaded is the one that contains your completed work.

**Rubric:**

|                              Item                              | Points Possible |
|:--------------------------------------------------------------:|:---------------:|
| Part 1 - Reading exercise, due before class: every exercise completed or attempted | 80 |
| Part 2 - In-class quiz at the start of class | 20 |
|         <div style="text-align: right">**Total**</div>         |        100      |

---

The following is not a part of the rubric, but specifies how you can lose points. For example: if you fail to upload your file correctly.

| **Reasons for Points Lost** |    **Amount**     |  
|:---------------------------:|:-----------------:|
|  File uploaded incorrectly  |       -10%        |
