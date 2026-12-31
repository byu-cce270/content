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

Once you're done, it should look similar to the screenshot below.

![completed Quote column](images/quote_column.png)

### Practice on Your Own

In a real world application, we would **nest** the MATCH function inside the VLOOKUP  function. We separated the MATCH and VLOOKUP functions into separate columns in this example so you can see how each one works. To **nest** the functions means to put one inside the other. Below is a written example of a MATCH function placed inside a VLOOKUP function.

`=VLOOKUP(B6, $K$1:$N$8, MATCH(D6, $K$1:$N$1, 0) ,FALSE)`

In fact, it is possible to combine all three of the functions we made in columns E, F, and G into a single formula. 

In your workbook, combine all three functions from columns E, F, and G into one formula in column I. The formula should return the exact same cost as quoted in column G.

<details markdown="1">
<summary><b>Hint: Formula Structure</b></summary>

The `Quote (Challenge)` column will have the following structure:

`= quantity * VLOOKUP(arg, arg, MATCH(arg, arg, arg), arg)`

"arg" is short for argument and represents the various inputs each function requires. You will determine which cell references or values go where.
</details>


---
---

RANDBETWEEN function
---

There are several functions in Excel that can generate random values. Random values can be useful in creating test data to make sure your future spreadsheets work as you think they should. We will focus only on the RANDBETWEEN function, but you can find info on [RAND](https://support.microsoft.com/en-us/excel/functions/rand-function){:target="blank"} and [RANDARRAY](https://support.microsoft.com/en-us/excel/functions/randarray-function){:target="blank") on their respective Microsoft Support page.

!!! note "To return a value"
    When we describe the output of a function, we will often say the function "returns" the output. The formula 3*5 returns the value 15. The MATCH function returns a column index number. We will use the term 'return' moving forward in the book.

RANDBETWEEN returns a random integer number between and including the two values that you provide. Integers are whole numbers, so RANDBETWEEN will not generate decimals. If you need a decimal number, you can generate a large number and then divide it by 100 or 1000 to get decimal values. 

The syntax for RANDBETWEEN is very simple:

    =RANDBETWEEN(lowest_value, highest_value)

RANDBETWEEN generates new values whenever the workbook recalculates. To make the values static (important if you want everyone that opens the workbook to see the same values), you can copy the cells, and then only paste the values they show instead of the forumlas. To do this:

1. select the generated cells (i.e. D2:D201), 
2. copy them, 
3. and select **Home -> Clipboard -> Paste (text, not image)  -> Paste Values -> Values**. 

Alternatively, you can see the paste menu if you click the clipboard icon that appears in the bottom right of the cell range once you paste the values. An example of the clipboard icon is shown in the screenshot below.

![image of the clipboard icon](images/clipboard_icon.png)

### Example - RANDBETWEEN

In your workbook, go to the second sheet titled `IF-IFS`. It is a list of 200 imaginary students and their imaginary exams. We are going to assign them random exam scores ranging from 0 to 100 points. 

Use the function RANDBETWEEN in cells `D2:D201` , i.e. the 'Points' column, to randomly assign scores from 0 to 100. Your worksheet should look similar to the screenshot below. Remember that exact values will be different in your workbook than in the example.

![Example of RANDBETWEEN](images/randbetween.png)

Copy cells `D2:D201` and paste only the values back. Once you're done, select one of the cells you just pasted. The formula bar should show only a integer, not the RANDBETWEEN function. Your workbook should look similar to the screenshot below. Again, the points in your workbook will be different.

![Image showing only an integer in the formula bar](images/integer_only.png)

---

## IF and IFS Functions

The **IF and IFS functions** are the if-then clauses of Excel. They can evaluate yes/no questions and return different results based on the answer. We call these yes/no questions **logical expressions**, or logical conditions. Instead of answering yes or no, logical expressions are either `TRUE` or `FALSE`. This binary true or false result is called a **boolean** value. 

Common yes/no questions in Excel are things like:

- Does cell C3 have a value greater than 5? 
- Is cell B2 and D2 the same value?
- Does cell F8 contain the word 'concrete' and nothing else?

These questions are then written as logical expressions like this:

- C3 > 5
- B2=D2
- F8='concrete'

IF functions only test a **single** logical expression. IFS functions can test **many** logical expressions one after the other. While they are similar, they are _not_ interchangeable. We'll now explore the syntax of these two functions and how they are different.

#### Syntax

The syntax for an **IF function** is as follows:

    =IF(logical_expression, value_if_true, value_if_false)

This is as simple as it gets. There is only one logical expression and only two possible outcomes. Both return values can be either words, numbers, or formulas. If value needs to be a word, make sure to put the word or phrase inside parenthesis like this: `"example"`. 

The syntax for an **IFS function** is as follows:

    =IFS(logical_test1, value_if_true1, logical_test2, value_if_true2, ...)

Notice that the IFS function does not have a `value_if_false` field, unlike the IF function. When a logical expression returns `TRUE`, the IFS function will return the value associated with that logical test. When a logical expression returns `FALSE`, the IFS function will move onto the next logical expression. If the IFS function goes through all of its logical expressions and none of them return true, the IFS function returns an error which shows up as `
#N/A` in the cell. 

Because IFS will return an error if none of the logical expressions returns `TRUE`, sometimes it can be helpful to make the last logical expression the word `TRUE`. While it doesn't look like much of an expression, this guarantees that the IFS function will return whatever final value you provide instead of returning an error.

!!! note "IFS returns the first TRUE result"
    The IFS function ends as soon as it comes across the first `TRUE` logical expression. Once one of the expressions is true, all others are skipped. Pay attention to the order of your logical expressions.

If you have a really complicated series of yes/no questions, called a **decision tree**, you can **nest** IF and IFS functions inside one another. Long, nested formulas can be difficult to read and understand. Avoid using overly complicated single-cell formulas. Instead, spread the different parts of the formula over multiple cells.

#### Example  - IF and IFS functions

In your workbook, we will use IF functions to determine if students passed their exam and IFS functions to determine their letter grade.

In `E2`, write a simple IF formula in the Pass/Fail column. Return "Pass" for a score greater than or equal to 60 and "Fail" for a score below 60. Fill the formula through `E201`. Your IF function should look similar to the screenshot below. Remember, the points in your workbook will be different than in the example.

![Example of IF function](images/IF_function.png)

In `F2`, use either an IFS formula to assign a letter grade based on the thresholds in the table below. Fill the formula through `F201`.

Grading Scale | Letter Grade |
|:-------------:|:------------:|
|   90 - 100    |      A       |
|    80 - 89    |      B       |
|    70 - 79    |      C       |
|    60 - 69    |      D       |
|     < 60      |      F       |

Once you're done, your workbook should look similar to the screenshot below. Notice how the last logical expression is set to `TRUE` rather than testing for a particular point value. Why is that? Remember, the points in your workbook will be different than in the example.

![Example of IFS function](images/IFS_function.png)

!!! note "More than one way to write an expression"
    Some logical expressions can be written in different ways. The example in the screenshot uses the less intuitive `D2>89` rather than `D2>=90` to illustrate this point.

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
