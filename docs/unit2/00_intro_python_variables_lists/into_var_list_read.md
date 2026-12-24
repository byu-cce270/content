#  Reading: Introduction to Python, Variables, and Lists

---

## Getting started with Python (Using Google Colab)

Google Colab is a cloud-based coding network that allows us to code using Python without downloading any software to our computers. On Google, search "colab" and that will take you to a blank Colab notebook. This is a tool like Google Sheets or Google Docs that can be found in your Google Drive.

We use Colab because it is free, easy to use, and you can access your notebooks from any computer with internet access. It also means that you don't have to worry about installing Python or any libraries on your computer and keeping them up to date.  Later in the course, we will provide instructions on how to install Python and Jupyter Notebooks on your own computer if you want to have that capability. All of the class assignments can be done in Colab.

You will be doing all your coding assignments in Colab. [https://colab.research.google.com/](https://colab.research.google.com/). You will need a Google account to use Colab. If you do not have one, you can create one for free. In most cases, we will give you a link to a Colab notebook that we have created for the assignment. You can then make a copy of the notebook and do your work in your copy.

There is a "Welcome to Colab" notebook that will give you a brief overview of how to use Colab. You can also find many tutorials on YouTube - however, we will be going over the basics in class.

The text book either has you create a .py file or use the Python console to write and run your code. You will be using Colab instead. You can create a new cell in Colab and write your code there. Then run the cell to see the results, just like you would in the Python console as described in the book. You can ignore the parts of the book that talk about creating a .py file or using the Python console. If you have any questions about using Colab or how it is different from the book, please ask in class.

## Storing and Turning In Your Colab Notebooks
Google Colab automatically saves your notebooks to your Google Drive. You can create a folder in your Google Drive to store all your class notebooks. 

When you are ready to turn in an assignment, you will download the notebook from Colab and upload that file to Learning Suite:

1. Run all of your cells one last time so that the output you want the TAs to see is stored in the notebook. In Colab you can do this with **Runtime | Run all**.
2. Save the notebook with **File | Save** (or Ctrl+S / Cmd+S) so your latest changes are written to Google Drive.
3. Go to **File | Download | Download .ipynb**. Your browser will download a file ending in `.ipynb`.
4. Go to the assignment in Learning Suite and upload that `.ipynb` file as an attachment.

!!! Note
    Download the **.ipynb** version, not the **.py** version. A `.py` file contains only your code — it loses your markdown text blocks and all of your cell output, which the TAs need in order to grade your work.

Your downloaded notebook will land in your Downloads folder by default. Just like the Excel part of the class, it helps to move it into your CCE 270 folder so you can find it again.

We encourage you to create folders on your Google Drive to keep your notebooks organized. By default, Colab saves your notebooks in the main directory of your Google Drive. You can move them to a different folder by dragging and dropping them in your Google Drive, or doing a "save as" and putting them in the correct folder. Be careful with saving as, as it will create a copy of the notebook and you can end up with multiple versions of the same notebook.


## Pre Class Reading Assignment

On the O'Reilly's website read Chapters 2 and 3 in _Python Crash Course, 3rd Edition_.

Here is a direct link to the reading:<br>
[PCC Chapter 2: Variables and Simple Data Types](https://learning.oreilly.com/library/view/python-crash-course/9781098156664/c02.xhtml){:target="_blank"}<br>
[PCC Chapter 3: Introducing Lists](https://learning.oreilly.com/library/view/python-crash-course/9781098156664/c03.xhtml#h1-502703c03-0001){:target="_blank"}

Click [here](../../resources/textbooks/textbooks.md){:target="_blank"} for a refresher on how to access the O'Reilly's website. Once you have signed in, the links above will take you directly to the chapters.

### What to Focus On

These sections line up directly with the [in-class exercise](into_var_list_class.md) and the [homework](into_var_list_hw.md):

| Chapter 2 section | Page | Used for |
|:---|:---:|:---|
| What Really Happens When You Run hello_world.py | 15 | Your first `print()` statement |
| Naming and Using Variables | 17 | Legal and illegal variable names |
| Avoiding Name Errors When Using Variables | 17 | Why a misspelled name fails |
| Strings | 19 | Single and double quotes |
| Numbers (Integers, Floats, Integers and Floats) | 26-27 | Variable types in the homework |

| Chapter 3 section | Page | Used for |
|:---|:---:|:---|
| Index Positions Start at 0, Not 1 | 34 | Finding the 6th item in a list |
| Adding Elements to a List | 37 | `append()` and `insert()` |
| Removing Elements from a List | 38 | `pop()` and `remove()` |
| Organizing a List | 42-44 | `sort()`, `reverse()`, and `len()` |
| Avoiding Index Errors When Working with Lists | 46 | Reading the error when an index is too large |

!!! Note "Beyond the textbook"
    A few things you will use are not in these chapters. `sum()`, `max()`, and `min()` appear in Chapter 4, which is next topic's reading, and `extend()`, `count()`, `index()`, `clear()`, and lists inside lists are not in the textbook at all. All of them are explained on the [in-class exercise page](into_var_list_class.md).

You will learn more if you follow along in a Colab notebook as you read the chapters. The exercises at the end of each chapter will be part of your pre-class quiz challenge. In the book, they have you write the code in the python consol or a text editor, but you will be using Colab. You can just create a cell in the Colab notebook and write your code there. Then run the cell to see the results, just like you would in the Python console as described in the book.

### Things to Look Out For

- In Python, square brackets **[]** indicate a list, and individual elements in the list are separated by commas. 
- Python considers the first item in a list to be at position 0, not position 1. To access an element in a list, write the name of the list followed by the index of the item enclosed in square brackets.
- There are many ways to organize a list, you can use the sort method or the reverse method.
- How do you add something to the end of the list and how do you add something to the middle of the list?
- What is the difference between deleting an item, popping or removing it?
- A list is always enclosed in a set of square brackets.
- A list can be composed of all variable types; integers, strings, or floats.
- Watch out for the different methods to edit lists, those will be used in the in-class workbook and homework!

---

## Pre-Class Quiz Challenge

Open a new Colab notebook and do the following:

### Exercises 1 - From Chapter 2

Create 3 different types of variables:

>
   - String<br>
   - Integer<br>
   - Float

Label each variable with a comment so that it is clear what type of variable it is. 

### Exercises 2 - From Chapter 3

In the same Colab notebook, complete Exercises 3-4, 3-5, and 3-6 found in chapter 3 of the textbook.

---

## Turning in/Rubric

**_REMINDER_** - For this class, **you will download your completed Colab notebook and upload the `.ipynb` file to Learning Suite**. Make sure the notebook you upload is for the correct assignment and contains your finished work.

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