# Reading: Lookups, Match, and IF Functions

---
## Introduction

In this chapter, we will learn about four new functions: VLOOKUP, MATCH, IF, and IFS. VLOOKUP and MATCH  are functions that allow us to look up data in other parts of the spreadsheet. IF and IFS are functions that let us create if-then scenarios inside Excel.

Before moving forward, make sure you understand relative, absolute, mixed, and named cell references. If any of those are unclear to you, review [Cells and Formulas](../../resources/excel_review/basic_excel_review.md) before continuing.

!!! note "Reading worksheet and range references"
    - `E6` means the cell at column E and row 6 on the current worksheet.
    - `A4:H17` means the rectangular range from `A4` through `H17`.
    - `Tables!A4:H17` means that range is on the **Tables** worksheet. The `!` separates the worksheet name from the cell or range.
    - If a worksheet name contains spaces, Excel uses apostrophes: `'Project Budget'!B5`.
    - Dollar signs lock a reference when a formula is filled or copied. For example, `$A$4:$H$17` remains fixed, while `A4:H17` can move.

    You can type a cross-sheet reference, or select the cells on the other worksheet while building the formula and let Excel insert the reference.

### Useful Shortcuts

| Task | Windows | Mac |
|---|---|---|
| Cycle through relative, absolute, and mixed references while editing a formula | `F4` | `Command+T` or `F4` |
| Jump to the edge of the current data region | `Ctrl+Arrow` | `Command+Arrow` |

The `F4` shortcut is especially useful for locking lookup ranges before filling a formula down a column.

### Set Up Your Workbook

First download the pre-class workbook: [Pre-Lookups-Match-IF.xlsx](Pre-Lookups-Match-IF.xlsx) Make sure to save a copy to the folder you created for this class. 

Read through the workbook. There are two sheets which you can switch between at the bottom of Excel. Ask yourself the following questions:
- What are the column names? 
- What kind of data is in each column? 
- What might be the purpose of this workbook?

---

## VLOOKUP and HLOOKUP Functions

The VLOOKUP and HLOOKUP functions are used to find values in a range of cells elsewhere in the workbook. VLOOKUP searches down a column, while HLOOKUP searches across a row. These functions are particularly useful when you have a large dataset and need to find specific information quickly.

The syntax for the VLOOKUP function is as follows:

    =VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])

where:

| Parameter      | Explanation                                                                                                                 |
|----------------|-----------------------------------------------------------------------------------------------------------------------------|
| lookup_value   | The value to be found in the first column of the lookup range.                                                              |
| table_array    | The range containing the lookup information. Use a cell reference or a defined name.                                       |
| col_index_num  | The column number within `table_array` from which the matching value must be returned.                                     |
| [range_lookup] | A logical value (`TRUE` or `FALSE`) that specifies whether you want VLOOKUP to find an exact match or an approximate match. |  

Square brackets in function syntax identify an optional argument. They explain the function; **do not type the brackets** in an Excel formula.

While Excel calls the second argument `table_array`, it can use any range of cells and does not have to be a formatted table.

The HLOOKUP syntax is similar to VLOOKUP accept the third argument is row number instead of a column number. We will not practice HLOOKUP in this lesson, but you should recognize what it does and how it differs from VLOOKUP.

You can find more information on VLOOKUP on the [Microsoft Support Page](https://support.microsoft.com/en-us/office/vlookup-function-0bbc8083-26fe-4963-8ab8-93a18ad188a1){:target="_blank"}.

### Example of VLOOKUP

In your workbook, look at the first sheet labeled `LOOKUP-MATCH`. This sheet is a list of customer orders with the service, quantity, and type. Eventually, we'll want the workbook to use the data provided in `K1:N8` to automatically calculate the quote. For simplicity, we'll ignore the `Type` column and focus only the `service` column.

To use a function, follow these general steps:

1. Type the `equal sign`
2. Type the name of the function
3. Type the opening `(`
4. Fill out the arguments (make sure to separate them with `,`)
5. Type the closing `)`

#### Start the VLOOKUP function
 
In cell `F2`, start typing the VLOOKUP function as shown in the screenshot below. Notice how Excel provides a tool tip listing the arguments (i.e. inputs) for the function. We can use this tool tip to guide us as we fill out the function.

![enter "=vlookup("](images/start_vlookup.png)

#### lookup_value

Set the lookup value to cell `B2`. Lookup_value determines what row VLOOKUP will pull data from and compares the content of `B2` to the first column of the table we'll point to in the next step.

#### table_array

Set the table array to `$K$1:$N$8`. This is the table with the blue header that contains the pricing information. It is important to use the `$` when defining the table array; if you don't use the `$`, the function will break when we try to copy and paste it later.

#### col_index_num

Set this value to `2` for now. The column index number tells VLOOKUP which column of the table array holds the data we are looking for. Column 1 is the `service` column. Column 2 is the `Full` column. We'll explain how to automatically adjust which column to search when we discuss the MATCH function.

#### [range_lookup]

Set this value to `false` for now. If we set this value to `true`, VLOOKUP has permission to look for an approximate match for the lookup_value we set earlier. An approximate match works great for numbers, but it is better to specify an exact match when working with text. If you do not explicitly set this value to `false`, VLOOKUP will assume an approximate match is okay.

Once you're done, it should look like the screenshot below.

![=VLOOKUP(B2,$K$1:$N$8,2,FALSE)](images/partial_vlookup.png)

**Copy and paste** cell `F2` into the rest of column F. There are two ways to do this. 

1. Select the cell and drag the green square in the bottom right corner down to `F25`.
2. Copy `F2`, select cells `F3:F25` and then paste the function.

Excel is smart enough to automatically adjust the cell references so they move with the function. If you select any of the cells in column F, you'll see that the lookup_value has changed from `B2` to `B#` to match whatever row you selected. This is why we have to use the `$` in the table array reference earlier. If we hadn't the table reference would have also moved down, breaking the function.

Once you're done, it should look similar to the screenshot below.

![Image of a the copied and pasted vlookup functions](images/pasted_vlookup.png)


## MATCH Function

The MATCH function returns the position of an item in a range of cells. It is often used with VLOOKUP to find the column index number. MATCH can also perform exact or approximate matches, similar to VLOOKUP, depending on the `match_type` specified.

The syntax of the MATCH function is as follows:

    =MATCH(lookup_value, lookup_array, [match_type])

where:

| Parameter    | Explanation                                                                                      |
|--------------|--------------------------------------------------------------------------------------------------|
| lookup_value | The value to be found in the range of cells.                                                     |
| lookup_array | The row or column containing the values to search. Use a cell reference or a defined name.       |
| [match_type] | An optional parameter that specifies how Excel matches `lookup_value` in `lookup_array`.         |

The `match_type` has three options, as shown in the table below. If it is omitted, Excel defaults to **1**. This performs an approximate match on values sorted in ascending order and returns the position of the largest value less than or equal to `lookup_value`. A value of **-1** requires descending order and returns the position of the smallest value greater than or equal to `lookup_value`. A value of **0** requires an exact match.

| Match Type |        Explanation        |
|:-----------:|:-------------------------:|
|      1      | Ascending Order (default) |
|      0      |        Exact Match        |
|     -1      |     Descending Order      |

When paired with VLOOKUP, MATCH allows you to perform a two-dimensional lookup in a range containing both rows and columns. 

You can find more information on the MATCH function on the [Microsoft Support Page](https://support.microsoft.com/en-us/office/match-function-e8dffd45-c762-47d6-bf89-533f4a37673a){:target="_blank"}.

### Example of MATCH

In your workbook, we'll go back and fix the column index number we put in the VLOOKUP function using the MATCH function. The end result is that the quote can now account for both the service and type of service in the customer order.

To use a function, follow these general steps:

1. Type the `equal sign`
2. Type the name of the function
3. Type the opening `(`
4. Fill out the arguments (make sure to separate them with `,`)
5. Type the closing `)`

#### Set up the MATCH function 

In cell `E2`, start the MATCH function. It should look similar to the screenshot below. Notice the tool tip that lists the arguments for the function. We'll use the tool tip to guide us as we write out the function.

![=MATCH(](images/start_match.png)

#### lookup_value

Set this to cell `D2`, the Type column.

#### lookup_array

Set this to be the header of the pricing table. Make sure to include all four blue cells, and to use `$`.

#### [match_type]

We are working with text, so we want an exact match. Set this value to `0`.

**Copy and paste** the function down to cell `E25`. 

Once you're done, it should look similar to the screenshot below. Column E should only have `2`, `3`, and `4`. If it has anything else, double check that your table array is correct. These numbers refer to columns 2, 3, and 4 of the pricing table with the blue header. 

![=MATCH(D2, $K$1:$N$1, 0)](images/complete_match.png)
#### Fix the VLOOKUP function

select cell `F2` again. Click into the **formula bar**. Change the col_index_num argument from `2` to `E2`. Copy and paste the updated VLOOKUP function to the rest of column F.

Once you're done, your workbook should look similar to the screenshot below.

![=VLOOKUP(B2,$K$1:$N$8,E2,FALSE)](images/complete_vlookup.png)

### Finish the LOOKUP-MATCH sheet

In your workbook, select cell `G2`. Enter the function: `=F2 * C2`. This function multiplies the calculated cost by the quantity to give a total for a quote.


### Practice on Your Own

In a real world application, we would **nest** the MATCH function inside the VLOOKUP  function. We separated the MATCH and VLOOKUP functions into separate columns in this example so you can see how each one works. To **nest** the functions means to put one inside the other. Below is a written example of a MATCH function placed inside a VLOOKUP function.

`=VLOOKUP(B6, $K$1:$N$8, MATCH(D6, $K$1:$N$1, 0) ,FALSE)`

In fact, it is possible to combine the functions we made in columns E, F, and G into a single formula. 

In your workbook, combine all three functions from columns E, F, and G into one formula in column I. The formula should return the exact same cost as quoted in column G.

<details markdown="1">
<summary><b>Hint: Formula Syntax</b></summary>

The `Quote (Challenge)` column will have the following structure:

`quantity * VLOOKUP(arg, arg, MATCH(arg, arg, arg), arg)`

"arg" is short for argument and represents the various inputs each function requires.
</details>

---

## IF/IFS Functions

### IF Statements

The **IF function** evaluates a logical condition and returns one value when the condition is `TRUE` and another value when it is `FALSE`. A logical condition evaluates to a Boolean value: `TRUE` or `FALSE`.

#### Syntax

The syntax for an IF statement is as follows:

    =IF(logical_expression, value_if_true, value_if_false)

An IF statement has three arguments:

- **logical_expression**: This is what is known as the conditional statement. This function can compare whether a number is greater than (**>**), less than (**<**), or if a number or text is equal to (**=**) in the given condition
- **value_if_true**: This is a placeholder for what will be returned if the given condition is found to be true.
- **value_if_false**: This is a placeholder for what will be returned if the given condition is found to be false.

#### Example Problem - IF Statement

Let's look at a simple example of an IF statement using strings. Here are a few fictional locations that have different types of material their driveways are made out of. Using an IF statement, we can quickly differentiate for specifically a concrete driveway.

![readingex1.png](images/readingex1.png)

We can write a single statement in cell C2, drag it down, and watch it populate with either a "Yes" or a "No" depending on the conditional statement we gave the function.

![readingex2.png](images/readingex2.png)

One more example is using a number. Using the length of a driveway, we can find which of the driveways are longer than the given distance of 75 ft.

![readingex3.png](images/readingex3.png)

Again, we can quickly populate the rest of the range by dragging the fill handle down.

![readingex4.png](images/readingex4.png)

---

### IFS Statements

The **IFS function** tests multiple logical conditions in order. It is useful for assigning categories when more than two outcomes are possible.

#### Syntax

The syntax for an IFS statement is as follows:

    =IFS(logical_test1, value_if_true1, [logical_test2, value_if_true2], ...)

IFS requires at least one logical-test/value pair. Additional pairs can be added as needed.

**Note:** More than one condition can be true, so IFS returns the value associated with the first condition that evaluates to `TRUE`. Order the conditions carefully. A final condition of `TRUE` can provide a default result.

#### Example Problem - IFS Statement

Using the same data as the IF example, we will categorize the driveway lengths into three tiers: short, medium, and long.

![An IFS formula classifying driveway lengths as long, medium, or short](images/readingex5fixed.png)

**Note:** The final condition is `TRUE`, which acts as the default. Any length that is not greater than 90 or greater than 50 is categorized as "Short," including a length of exactly 50 ft.

Dragging them down, we can see the final result. Now each driveway is nicely categorized by its length.

![Completed driveway-length categories produced by the IFS formula](images/readingex6.png)

#### Nested IF Compared with IFS

Several outcomes can also be handled by placing one IF function inside another. For example, both formulas below assign the same letter grade.

Nested IF:

    =IF(E2>=90,"A",IF(E2>=80,"B",IF(E2>=70,"C",IF(E2>=60,"D","F"))))

IFS:

    =IFS(E2>=90,"A",E2>=80,"B",E2>=70,"C",E2>=60,"D",TRUE,"F")

The nested IF formula works, but IFS is often easier to read and revise when there are many outcomes. In both formulas, the conditions are ordered from the highest grade threshold to the lowest.

---

## Pre-Class Quiz Challenge


Look below for a solution to see if you did it correctly and for some hints. (Click on the **bold** words to see the hints)

<details markdown="1">
<summary><b>Solution</b></summary>

For any customer with the Service: "Sidewalk Replacement", Quantity: "10", and Type: "Full", the cost should be $1,890. You can test this by overwriting the formulas that are randomly generated in the "Service" and "Type" columns with these values.
</details>



<details markdown="1">
<summary><b>Hint 2: N/A Errors</b></summary>

If you are getting several `#N/A` errors, check the `range_lookup` argument in VLOOKUP and the `match_type` argument in MATCH. Review the reading if needed.
</details>

<details markdown="1">
<summary><b>Hint 3: N/A Errors Part 2</b></summary>
  
Use `FALSE` for `range_lookup` and `0` for `match_type`.
</details>
<br>

Next, look at the **IF-IFS** worksheet. It is a simple grade book for a class. You will use IF and IFS to assign points, pass/fail status, and letter grades to students.

7. In `D2`, use RANDBETWEEN to give points to students randomly. Points should be between 0 and 100. Fill the formula through `D201`. RANDBETWEEN generates new values whenever the workbook recalculates. To make the values static, select the generated cells, copy them, and use Paste Special > Values. This replaces the formulas with their current values. If you need help, look at the solution below.

8. In `E2`, write a simple IF formula in the Pass/Fail column. Return "Pass" for a score greater than or equal to 60 and "Fail" for a score below 60. Fill the formula through `E201`.

9. In `F2`, use either a nested IF formula or an IFS formula to assign a letter grade based on the following thresholds. Fill the formula through `F201`. The IFS version is usually easier to read.

| Grading Scale | Letter Grade |
|:-------------:|:------------:|
|   90 - 100    |      A       |
|    80 - 89    |      B       |
|    70 - 79    |      C       |
|    60 - 69    |      D       |
|     < 60      |      F       |

<details markdown="1">
<summary><b>IF and IFS hint</b></summary>

For a nested IF, place the next IF in the `value_if_false` argument. For IFS, test the grade thresholds from highest to lowest and use `TRUE` as the final default condition.
</details>

Look below for a solution to see if you did it correctly and for some hints. (Click on the **bold** words to see the hints)


<details markdown="1">
<summary><b>RANDBETWEEN Function</b></summary>
  
=RANDBETWEEN(0,100)
</details>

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
