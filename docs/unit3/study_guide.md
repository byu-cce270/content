# Unit 3 Final Exam Study Guide

The final exam will be comprehensive, but will feature a significant amount of content from Unit 3. This study guide is designed to help you review and prepare for the Unit 3 content on the exam. It includes a summary of core concepts, a practice quiz with answers, and a glossary of key terms.

!!! Note
    This study guide is not exhaustive. Be sure to review the course reading content, in-class exercises, homework assignments, and any additional materials provided by your instructor.

## Core Concepts Summary

### NumPy

#### Chapter 4: Understanding Data Types in Python

This chapter explains why NumPy arrays exist and how to create them.

* **Core Idea**: A Python list can hold items of any type, so every item carries its own type information. A NumPy array holds items of one fixed type, which makes it much more compact and much faster for numerical work.
* **Creating Arrays from Lists**: **np.array([1, 2, 3])** turns a list into an array. If the list mixes integers and floats, NumPy converts every item to the more general type (float). Use **dtype** to set the type yourself, e.g., **np.array([1, 2, 3], dtype='float32')**.
* **Creating Arrays from Scratch**:
    * **np.zeros(10)**, **np.ones((3, 5))**, **np.full((3, 5), 3.14)**: Arrays filled with a single value.
    * **np.arange(0, 10, 2)**: Values from a start up to, but not including, a stop, with a given step: **[0 2 4 6 8]**.
    * **np.linspace(0, 1, 5)**: A given number of evenly spaced values from a start to a stop, including the stop: **[0. 0.25 0.5 0.75 1.]**.
    * **np.random.rand(5)**: Random values between 0 and 1. **np.random.randint(0, 10, 5)**: Random integers from 0 up to, but not including, 10.
    * **np.eye(3)**: A 3x3 identity matrix.

#### Chapter 5: The Basics of NumPy Arrays

This chapter introduces NumPy arrays, the foundation for data manipulation in Python.

* **Core Idea**: Data manipulation in Python, including with tools like Pandas, is built around the NumPy array.
* **Array Attributes**: Used to determine the characteristics of an array.
    * **ndim**: The number of dimensions.
    * **shape**: A tuple indicating the size of each dimension.
    * **size**: The total number of elements in the array.
    * **dtype**: The data type of the array elements (e.g., int64, float64).
* **Array Indexing**: Accessing single elements.
    * One-dimensional: Use square brackets **[]** with a zero-based index. Negative indices access elements from the end of the array.
    * Multi-dimensional: Use a comma-separated tuple of indices **[row, column]**.
    * Type Coercion: NumPy arrays have a fixed type. Assigning a float to an integer array will result in the value being silently truncated.
* **Array Slicing**: Accessing subarrays.
    * Syntax: **x[start:stop:step]**. Defaults are start=0, stop=size of dimension, step=1.
    * One-dimensional: Slicing creates subarrays. A negative step value reverses the array.
    * Multi-dimensional: Use comma-separated slices **[:2, :3]** (first two rows, first three columns). A single colon **:** is an empty slice that selects all elements in that dimension.
    * Views vs. Copies: NumPy array slices are views of the original array, not copies. Modifying a slice will change the original array. To create a copy, use the **.copy()** method.
* **Reshaping of Arrays**: Changing an array's shape.
    * **.reshape()**: Method to change the shape, e.g., **.reshape(3, 3)** for a 3x3 grid.
    * **np.newaxis**: A convenient way to convert a 1D array into a 2D row or column vector, e.g., **x[:, np.newaxis]** creates a column vector.
* **Joining and Splitting of Arrays**:
    * Concatenation:
        * **np.concatenate()**: Joins a sequence of arrays along a specified axis (axis=1 for column-wise).
        * **np.vstack()**: Stacks arrays vertically (row-wise).
        * **np.hstack()**: Stacks arrays horizontally (column-wise).
    * Splitting:
        * **np.split()**: Splits an array into multiple subarrays at specified indices. N split points result in N + 1 subarrays.
        * **np.hsplit()**: Splits an array horizontally.
        * **np.vsplit()**: Splits an array vertically.
#### Chapter 6: Computation on NumPy Arrays: Universal Functions

This chapter covers vectorized operations and universal functions that make NumPy computations fast and efficient.

* **Core Idea**: Vectorized operations, implemented through NumPy's universal functions (ufuncs), are significantly faster than Python loops for computations on arrays.
* **The Slowness of Loops**: Python's dynamic, interpreted nature (CPython) involves type-checking and function dispatches in each loop cycle, making it slow for large-scale numerical operations. Vectorized operations push the loop into the compiled layer of NumPy for massive speed gains.
* **Universal Functions (Ufuncs)**:
    * Definition: Functions that perform efficient, element-wise operations on values in NumPy arrays.
    * Types:
        * Unary ufuncs: Operate on a single input (e.g., **np.negative**, **np.abs**).
        * Binary ufuncs: Operate on two inputs (e.g., **np.add**, **np.multiply**).
* **Available Ufuncs**:
    * Array Arithmetic: Standard operators **+**, **-**, **\***, **/**, **//** , **\*\***, **%** are wrappers for ufuncs like **np.add**, **np.subtract**, etc. For example, **a + b** adds two arrays element by element, with no loop.
    * Absolute Value: **abs()** or **np.absolute()** (**np.abs**).
    * Trigonometric Functions: **np.sin**, **np.cos**, **np.tan**, and their inverses (**np.arcsin**, etc.). They work in radians.
    * Exponents and Logarithms: **np.exp** (e), **np.exp2** (2^x), **np.power** (general exponentiation), **np.log** (natural log), **np.log2**, **np.log10**.
#### Chapter 7: Aggregations: min, max, and Everything in Between

This chapter covers functions that summarize an array with a single number.

* **Core Idea**: An aggregation computes one summary value, such as a sum, mean, or maximum. NumPy's aggregations are much faster than Python's built-in functions.
* **Sum, Min, and Max**: **np.sum(x)**, **np.min(x)**, and **np.max(x)**, or the method forms **x.sum()**, **x.min()**, and **x.max()**. **np.sum** is much faster than Python's built-in **sum**.
* **Multidimensional Aggregates**: By default, an aggregation covers the whole array. The **axis** argument names the dimension to collapse: **M.sum(axis=0)** sums each column, and **M.sum(axis=1)** sums each row.
* **Other Aggregation Functions**: **np.mean**, **np.median**, **np.std** (standard deviation), **np.var**, **np.percentile**, **np.argmin** and **np.argmax** (the index of the smallest or largest value), and **np.any** and **np.all**.
* **Missing Values**: NaN-safe versions such as **np.nansum** and **np.nanmean** ignore NaN values.
#### Chapter 11: Sorting Arrays

This chapter covers sorting values in an array.

* **np.sort(x)**: Returns a sorted copy of **x** and leaves **x** unchanged. **x.sort()** sorts **x** in place.
* **np.argsort(x)**: Returns the indices that would sort **x**. Use them to put a related array in the same order.
* **Sorting Along Rows or Columns**: **np.sort(M, axis=0)** sorts each column, and **np.sort(M, axis=1)** sorts each row. Each row or column is sorted on its own, so values that were in the same row are no longer lined up.
* **Partial Sorts**: **np.partition(x, k)** moves the k smallest values to the front, in no particular order.
### Matplotlib

#### Chapter 15: Generating Data (and Plotting with Matplotlib)

This chapter introduces Matplotlib, Python's primary library for creating data visualizations.

* **Core Idea**: Matplotlib is a mathematical plotting library for creating data visualizations like line graphs and scatter plots.
* **Installation**: Use **pip install --user matplotlib**.
* **Plotting a Simple Line Graph**:
    * Import the library: **import matplotlib.pyplot as plt**.
    * Create a figure and axes: **fig, ax = plt.subplots()**. **fig** is the entire figure; **ax** is a single plot.
    * Plot data: **ax.plot(input_values, squares)**. If only one list is provided, it's treated as y-values with an implicit x-index starting at 0.
    * Display the plot: **plt.show()**.
* **Customization**:
    * Line Thickness: **linewidth** parameter in **ax.plot()**.
    * Titles and Labels: **ax.set_title()**, **ax.set_xlabel()**, **ax.set_ylabel()**. **fontsize** parameter controls text size.
    * Tick Marks: **ax.tick_params(labelsize=14)**.
    * Styles: Use pre-defined styles for aesthetics: **plt.style.use('seaborn-v0_8')**.
* **Scatter Plots with scatter()**:
    * Plot a series of points: **ax.scatter(x_values, y_values, s=100)**. The **s** argument controls point size.
    * Custom Colors: Use the **color** argument with a color name (e.g., **'red'**) or an RGB tuple (e.g., **(0, 0.8, 0)**).
    * Colormaps: Use a gradient of colors to represent data values. Pass a list of values to the **c** argument and specify the colormap with **cmap** (e.g., **c=y_values, cmap=plt.cm.Blues**).
* **Axis Range**: Set axis limits with **ax.axis([xmin, xmax, ymin, ymax])**.
* **Saving Plots**: Save a figure to a file using **plt.savefig('filename.png', bbox_inches='tight')**. The **bbox_inches='tight'** argument trims extra whitespace.
#### Chapter 25: General Matplotlib Tips

This chapter provides essential tips and conventions for working with Matplotlib effectively.

* **Standard Imports**: **import matplotlib as mpl**, **import matplotlib.pyplot as plt**.
* **Showing Plots**:
    * In a Script: Use **plt.show()** at the end of the script to open an interactive window.
    * In IPython Shell: Use **%matplotlib** magic command to enable interactive mode.
    * In Jupyter Notebook:
        * **%matplotlib inline**: Embeds static plot images directly in the notebook.
        * **%matplotlib notebook**: Embeds interactive plots in the notebook.
* **Saving Figures**: The **fig.savefig('my_figure.png')** method saves the figure. The file format is inferred from the extension.
* **Two Interfaces**:
    * MATLAB-style (State-based): Uses **plt** functions (**plt.plot**, **plt.subplot**) that act on the "current" active figure and axes. Convenient for simple plots.
    * Object-oriented: Explicitly create and operate on Figure and Axes objects (**fig, ax = plt.subplots(2); ax[0].plot(...)**). More powerful and flexible for complex plots.
#### Chapter 26: Simple Line Plots

This chapter covers the fundamentals of creating and customizing line plots in Matplotlib.

* **Figure and Axes**: A **plt.Figure** is the container for all plot elements. A **plt.Axes** is the bounding box with ticks and labels where data is plotted.
* **Plotting**: Use **ax.plot(x, y)** to create a line plot on a specific Axes object. Multiple calls to **.plot()** will overlay lines on the same axes.
* **Line Colors and Styles**:
    * **color**: Can be specified by name (**'blue'**), short code (**'g'**), grayscale (**'0.75'**), hex code (**'#FFDD44'**), RGB tuple (**1.0, 0.2, 0.3**), or HTML name (**'chartreuse'**).
    * **linestyle**: Can be specified by name (**'solid'**, **'dashed'**) or code (**'-'**, **'--'**).
    * Shorthand: A combined string can set style, color, and marker: **'-g'** for a solid green line.
* **Axes Limits**:
    * **plt.xlim()** and **plt.ylim()** set limits for x and y axes.
    * **plt.axis()**: A related method.
        * **plt.axis('tight')**: Tightens bounds around the data.
        * **plt.axis('equal')**: Sets an equal aspect ratio.
* **Plot Labels**:
    * **plt.title()**, **plt.xlabel()**, **plt.ylabel()**.
    * Object-oriented equivalents start with **set_**: **ax.set_title()**, **ax.set_xlabel()**, etc. The **ax.set()** method can set multiple properties at once.
* **Legends**:
    * **plt.legend()** creates a legend.
    * Use the **label** keyword in plot calls to define legend entries: **plt.plot(x, y, label='my line')**.
#### Chapter 27: Simple Scatter Plots

This chapter covers scatter plots, which are useful for visualizing relationships between two numerical variables.

* **Using plt.plot**: A scatter plot can be made with **plt.plot** by providing a marker style character (e.g., **'o'**, **'.'**, **'x'**) instead of a line style.
* **Using plt.scatter**: A more powerful function for creating scatter plots.
    * Key Advantage: Allows properties of each individual point (size, color, transparency) to be controlled or mapped to data.
    * Arguments:
        * **c**: Maps point color to data values. Use with **plt.colorbar()** to show the color scale.
        * **s**: Maps point size to data values.
        * **alpha**: Adjusts the transparency level.
    * Efficiency Note: For large datasets (> few thousand points), **plt.plot** is more efficient than **plt.scatter** because scatter must render each point individually.
* **Error Bars**:
    * **plt.errorbar(x, y, yerr=dy, fmt='.k')**: Creates a plot with error bars. **yerr** specifies the error size. **fmt** controls point/line appearance.
    * Customization: Can change **ecolor**, **elinewidth**, **capsize**, etc.
* **Continuous Errors**: Use **plt.fill_between(x, y_lower, y_upper)** to show a continuous error region, useful for things like Gaussian process regression fits.
#### Chapter 29: Customizing Plot Legends

This chapter explains how to create and customize legends to make plots more informative and professional.

* **Simple Creation**: **ax.legend()** automatically creates a legend for any plot elements with a label.
* **Customization**:
    * **loc**: Specifies location (e.g., **'upper left'**).
    * **frameon**: Toggles the legend frame.
    * **ncol**: Sets the number of columns.
    * **fancybox**, **shadow**, **framealpha**, **borderpad**: Control aesthetic properties.
* **Choosing Legend Elements**:
    * The legend includes all elements with a label attribute.
    * Alternatively, pass a list of line objects and a list of labels to **plt.legend()**: **plt.legend(lines[:2], ['first', 'second'])**.
* **Legends for Point Size**: Create a legend for features like point size by plotting "fake" data (empty lists) with the desired marker size and a label.
* **Multiple Legends**: Matplotlib only supports one legend per axes by default. To add more, you must create a new Legend artist from scratch and manually add it to the axes using **ax.add_artist(leg)**.
#### Chapter 32: Text and Annotation

This chapter covers adding text and annotations to plots for better communication of insights.

* **Adding Text**: Use **ax.text(x, y, "My Text", ...)** to place text at a specific data coordinate. Keywords like **ha** (horizontal alignment) and style dictionaries control appearance.
* **Coordinate Systems (Transforms)**:
    * **ax.transData**: Default. Coordinates are tied to the data.
    * **ax.transAxes**: Position is specified as a fraction of the axes size (from 0 to 1), independent of data limits.
    * **fig.transFigure**: Position is specified as a fraction of the figure size.
* **Annotation with Arrows**:
    * **ax.annotate('text', xy=(x, y), xytext=(tx, ty), arrowprops=dict(...))**.
    * **xy**: The point to annotate (data coordinates).
    * **xytext**: The position of the text.
    * **arrowprops**: A dictionary controlling the arrow's appearance (e.g., **facecolor**, **shrink**, **arrowstyle**, **connectionstyle**). This is highly flexible but often requires manual tweaking.
#### Bar Charts

* **plt.bar(categories, values)** (or **ax.bar(...)**) draws a bar chart, which compares quantities across categories: **plt.bar(['A', 'B', 'C'], [1, 2, 3])**.
### Introduction to Pandas

#### Chapter 13: Introducing Pandas Objects

This chapter introduces the two core data structures in Pandas: the Series and the DataFrame.

* **Core Idea**: Pandas objects are like enhanced NumPy arrays where rows and columns are identified by labels instead of just integer indices.
* **The Series Object**:
    * A one-dimensional array of indexed data.
    * Combines a sequence of values with an index.
    * As a NumPy Array: The values are a NumPy array. Can be accessed via integer index slicing (**data[1:3]**). The key difference is the explicit index in Pandas vs. the implicit index in NumPy.
    * As a Dictionary: Maps typed keys (the index) to a set of typed values. Can be created from a dictionary. Supports dictionary-style access (**data['b']**) and slicing on the explicit index (**data['a':'c']**).
    * Construction: **pd.Series(data, index=index)**.
* **The DataFrame Object**:
    * A two-dimensional array with both explicit row and column indices.
    * As a NumPy Array: Can be seen as an analog of a 2D array. The **.values** attribute returns the underlying NumPy data.
    * As a Dictionary of Series: A collection of Series objects that share the same index. Indexing with a column name (**data['area']**) returns a Series.
    * Construction: Can be created from a single Series, a list of dictionaries, a dictionary of Series, a 2D NumPy array, or a NumPy structured array.
#### Chapter 14: Data Indexing and Selection

This chapter covers selecting data from a DataFrame. (Read only the Data Selection in DataFrames section.)

* **As a Dictionary**: **data['area']** selects one column as a Series. Attribute-style access (**data.area**) also works, but it fails when the column name matches a DataFrame method. Assigning to a new name, as in **data['density'] = data['pop'] / data['area']**, adds a column.
* **As a 2D Array**: **data.values** returns the underlying NumPy array, and **data.T** swaps the rows and columns.
* **Indexers loc and iloc**:
    * **data.iloc[...]**: Selects by integer position, Python-style, so the end of a slice is excluded: **data.iloc[:3, :2]** is the first three rows and first two columns.
    * **data.loc[...]**: Selects by the explicit labels, and the end of a slice is included: **data.loc[:'Illinois', :'pop']**.
    * A mask and a list of columns can be combined: **data.loc[data.density > 120, ['pop', 'density']]**.
* **Additional Conventions**: Without an indexer, a slice selects rows (**data[1:3]**), and so does a mask (**data[data.density > 120]**).
#### Working with DataFrames

* **Reading Files**: **pd.read_csv('file.csv')** and **pd.read_excel('file.xlsx')**. For Excel files, **sheet_name** picks the sheet and **header** gives the row (zero-indexed) that holds the column names.
* **Setting the Index**: **df.set_index('Name', inplace=True)** makes a column the row labels, so **df.loc['Bob']** selects Bob's row.
* **New Columns**: Assign to a new column name: **df['New Income'] = df['Income'] * 1.10**. **pd.cut()** sorts values into labeled bins, and **df['Income'].apply(func)** applies a function to every value in a column.
* **Filtering**: A condition inside the brackets selects rows: **df[df['Age'] > 30]**.
* **Adding and Removing Rows**: **df.loc['Frank'] = [...]** adds a row. **df.drop('Alice', inplace=True)** removes one.
* **Inspecting**: **df.head()** and **df.tail()** show the first and last 5 rows. **df.info()** lists each column's data type and number of non-null values. **df.describe()** gives the count, mean, standard deviation, min, max, and quartiles of each numeric column.
* **Sorting**: **df.sort_values(by='Income', ascending=False)** sorts the rows by a column, largest first.
* **Exporting**: **df.to_csv('data.csv')** and **df.to_excel('data.xlsx')**. Add **index=False** to leave the index out of the file.
* **Plotting**: **df['Income'].plot()** draws a line plot, and **kind='bar'** or **kind='hist'** draws other types. Options such as **title**, **xlabel**, and **ylabel** label the plot. You can also pass columns to Matplotlib directly: **plt.scatter(df['Age'], df['Income'])**.
### Continuing with Pandas

#### Chapter 18: Combining Datasets: concat and append

This chapter covers methods for combining multiple DataFrames or Series into a single structure.

* **pd.concat()**: The primary function for simple concatenation of Series and DataFrame objects.
    * Behavior: Stacks objects along an axis (default is axis=0, row-wise).
    * Duplicate Indices: Pandas concatenation preserves indices, which can result in duplicates.
        * **verify_integrity=True**: Raises an exception if there are duplicate indices.
        * **ignore_index=True**: Creates a new integer index for the result.
        * **keys=[...]**: Creates a hierarchical index (MultiIndex) to distinguish the original data sources.
    * Concatenation with Joins: When concatenating DataFrames with different columns:
        * **join='outer'** (default): Creates a union of the columns, filling missing values with NaN.
        * **join='inner'**: Creates an intersection of the columns.
* **The .append() Method**: The book describes **df1.append(df2)**, but it was removed in pandas 2.0. Use **pd.concat([df1, df2])** instead.
#### Chapter 19: Combining Datasets: merge and join

This chapter covers database-style joins for combining DataFrames based on common keys.

* **Core Idea**: **pd.merge** combines two DataFrames by matching the values in a key column, like a database join.
* **Categories of Joins**:
    * One-to-one: Each key appears exactly once in each DataFrame.
    * Many-to-one: A key appears multiple times in one DataFrame and once in the other.
    * Many-to-many: A key appears multiple times in both DataFrames.
* **Specifying the Merge Key**:
    * Implicitly: **pd.merge** automatically uses column names that are common to both DataFrames.
    * **on**: Explicitly specify the key column name(s).
    * **left_on** and **right_on**: Specify key column names when they differ between the DataFrames.
    * **left_index=True** and **right_index=True**: Merge on the DataFrame indices.
    * **.join()** method: A convenience for performing an index-based merge.
* **Set Arithmetic for Joins (the how keyword)**:
    * **how='inner'** (default): Intersection of keys.
    * **how='outer'**: Union of keys. Fills missing data with NaN.
    * **how='left'**: Uses keys from the left DataFrame only.
    * **how='right'**: Uses keys from the right DataFrame only.
* **Overlapping Column Names**: If DataFrames have non-key columns with the same name, **pd.merge** appends **_x** and **_y** by default. This can be customized with the **suffixes** keyword.
#### Chapter 20: Aggregation and Grouping

This chapter covers aggregation operations and the powerful split-apply-combine pattern using GroupBy.

* **Simple Aggregations**: Series and DataFrames have methods like **.sum()**, **.mean()**, **.min()**, **.max()**, etc. By default, DataFrame aggregations operate column-wise. Use **axis='columns'** to aggregate row-wise.
* **.describe()**: A convenience method that computes several common aggregates for each column.
* **GroupBy: Split-Apply-Combine**:
    * Core Idea: A powerful operation for computing aggregates on subsets of data.
    1. **Split**: The data is broken up into groups based on a specified key.
    2. **Apply**: A function (aggregation, transformation, filter) is applied to each individual group.
    3. **Combine**: The results are merged into an output object.
* **The GroupBy Object**:
    * **df.groupby('key')** returns a DataFrameGroupBy object, which is a special "view" of the DataFrame. No computation happens until an aggregation is applied (lazy evaluation).
    * Column indexing: **df.groupby('key')['column']** selects one column from each group, e.g., **df.groupby('Type')['Cost'].sum()**.
* **Grouping by Several Columns**: **df.groupby(['A', 'B']).sum()** groups by every combination of the two columns. The result has a two-level index.
#### Missing Values (NaN)

* **NaN** (Not a Number) marks a missing value. Deal with NaN values before you calculate with the data.
* **df.isna()**: True wherever a value is missing.
* **df.fillna(0)**: Replaces each NaN with a value.
* **df.ffill()** and **df.bfill()**: Fill each NaN with the last valid value before it (forward fill) or the next valid value after it (backward fill).
* **df.dropna()**: Removes every row that contains a NaN. **df.dropna(axis=1)** removes those columns instead.
#### Dates and Times

* **pd.to_datetime(df['date'])**: Converts a column of date strings to datetime values, so Pandas can select, resample, and plot by date.
* **df.set_index('date', inplace=True)**: Makes the dates the index, so **df.loc['2022-01-02']** selects one day and **df.loc['2022-01-02':'2022-01-05']** selects a range of days.
* **pd.date_range(start='2022-01-01', end='2022-01-10')**: Creates a sequence of dates.
* **df.resample('M').sum()**: Changes time-indexed data to a new frequency, such as daily to monthly, combining the values in each period. Other codes include **'D'** (daily), **'W'** (weekly), and **'H'** (hourly).
### Using Python Locally

* **Running Python Locally**: Write your code in a **.py** file, which is a plain text file, and run the whole file from the terminal: **python myfile.py** (**python3** on most Macs). Turn on file name extensions so a file you name **myfile.py** isn't secretly **myfile.py.txt**.
* **Packages**: Colab comes with numpy, pandas, and matplotlib, but your computer doesn't. Install each package once per computer with **pip install numpy pandas matplotlib** (**pip3** on most Macs).
* **VS Code**: An IDE (Integrated Development Environment) with a file browser, a code editor, a built-in terminal, a Source Control panel for Git, and AI coding agents.
* **The Terminal**: Commands act on the folder the terminal is in, called the **working directory**. **pwd** shows it, **ls** (Mac) or **dir** (Windows) lists its files, **cd folder** moves into a folder, **cd ..** moves up one, **mkdir folder** makes a folder, and **Ctrl+C** stops a running program. Press Tab to finish a file or folder name. **No such file or directory** usually means you are in the wrong folder.
* **Git and GitHub**:
    * **Git** keeps a history of the changes in a project folder, called a **repository**. A **commit** is a saved snapshot of every file in the folder, with a message describing what changed.
    * **GitHub** stores copies of repositories online. **Push** sends your commits to GitHub, **pull** brings down commits made from another computer, and **clone** downloads a copy of a repository for the first time.
    * In VS Code's Source Control panel, **Initialize Repository** starts tracking a folder, **Publish Branch** puts it on GitHub, and **Sync Changes** pushes new commits.
    * The workflow is **change, test, commit, push**. If a change breaks something, discard it and you are back at your last commit.
    * On a team, pull at the start of every work session and push after every change that works.
    * A **merge conflict** happens when two people change the same lines. Avoid them by agreeing on who works on what. If one happens, have the agent explain both versions and recommend how to combine them, and approve its plan before it changes anything.

### Agentic Coding: Web Apps

* **Coding Agents**: Copilot, Codex, and Claude Code read, write, and run code across a whole project.
* **Web Apps**: A single **index.html** file holds the HTML (content), CSS (appearance), and JavaScript (behavior). **GitHub Pages** publishes it from a public repository, with **index.html** at the top level.
* **AGENTS.md**: A file at the top of the project that the agent reads at the start of every conversation, so its rules work like instructions you give every time. Use it to have the agent keep a **prompt log** in **prompts.md**: each request, what the agent changed, and whether it worked.
* **The Workflow**: Work in small steps. Asking the agent to do too much at once makes it hard to understand what it did and to find what broke.
    1. Set up the project folder, with **AGENTS.md**, **spec.md**, **prompts.md**, and **index.html** at the top level.
    2. Write a first draft of the **spec** (**spec.md**) with Purpose, Inputs, Calculations, Outputs, Look and feel, Validation, and Out of scope.
    3. **Work through the spec with the agent**, with nothing built: the whole spec first, then one section at a time, then the whole spec again.
    4. **Build in stages**: plan the stages with the agent, build a mockup first, then build and test one stage at a time.
    5. Run the app and check for errors in the browser's developer console.
    6. **Validate** against a case whose answer you know is correct.
    7. Review the changes in Source Control and have the agent commit after each stage that works.
    8. Add one feature at a time: work it out with the agent, update the spec, then build, test, and commit.

### Agentic Coding: Desktop Apps

* **Desktop Apps**: Python apps with their own windows, buttons, and plots, built with **Tkinter** (which comes with Python) or alternatives such as CustomTkinter and PySide6. The agent writes the interface code; you manage the spec and the validation.
* **Same Process**: Follow the web app workflow. Ask the agent to update the spec for a Python desktop app using Tkinter, which adds a **Platform** section.
* **The Agent Runs the Validation Cases**: Ask the agent to run the validation cases in the spec and report a table of expected versus actual values, and to rerun them after every change. A change that breaks something that used to work is one of the most common problems in agent-built code.
* **More Cases**: The agent is good at finding cases worth testing, including edge cases and property checks. Ask it to suggest more and to work out their expected values from the spec's equations.
* **Sharing**: GitHub Pages can't run a desktop app. Push the code to a GitHub repository with a **README.md** that says what the app does, which packages to install, and the command that starts it.


## Practice Quiz

Sample questions to help you prepare for the final exam. Answers are provided at the end of the quiz.

**True/False Questions**

1. When using Pandas, df.loc[0] always selects the first row of the DataFrame.

2. In NumPy, array slices are copies of the original data by default.

3. Vectorized operations in NumPy are generally slower than equivalent Python loops.

4. The plt.show() command is required to save a figure to a file using fig.savefig().

5. In Matplotlib, ax.text() anchors text based on pixel coordinates by default.

6. The pd.merge() function can only perform inner joins.

7. By default, df.dropna() removes every row that contains a NaN value.

8. To have an agent turn a web app into a desktop app, you change the spec to describe a desktop app and follow the same process.

9. np.arange(0, 10, 2) includes the value 10.

10. A GroupBy object in Pandas performs its calculations immediately upon creation.

11. When slicing a DataFrame by label with df.loc['a':'d'], the row labeled 'd' is included in the result.

12. The plt.scatter function is less efficient for large datasets than plt.plot with a marker style.

13. np.vstack and np.concatenate with axis=1 perform the same operation.

14. The ax.transAxes coordinate system in Matplotlib is dependent on the data limits of the plot.

15. In pd.concat, setting ignore_index=True will preserve the original indices from the concatenated DataFrames.

**Multiple Choice Questions**

1. Which attribute of a NumPy array returns the total number of elements?<br>
a) shape<br>
b) ndim<br>
c) size<br>
d) dtype

2. What is the output of np.sum(np.arange(1, 5))?<br>
a) array([1, 3, 6, 10])<br>
b) 10<br>
c) array([1, 2, 3, 4])<br>
d) 24

3. Which of the following creates a Pandas Series with an explicit index?<br>
a) pd.Series([1, 2, 3])<br>
b) pd.Series([1, 2, 3], index=['a', 'b', 'c'])<br>
c) pd.Series({'a':1, 'b':2, 'c':3}, implicit=True)<br>
d) pd.Series.from_array([1, 2, 3])

4. To select rows 2 through 4 (inclusive by integer position) from a DataFrame df, which syntax is correct?<br>
a) df[2:4]<br>
b) df.loc[2:4]<br>
c) df.iloc[2:5]<br>
d) df.slice[2:4]

5. In Matplotlib's object-oriented interface, what is the common variable name for the object representing a single plot's bounding box, ticks, and labels?<br>
a) fig<br>
b) plt<br>
c) plot<br>
d) ax

6. How do you change the color of a line to red in plt.plot()?<br>
a) plt.plot(x, y, linecolor='red')<br>
b) plt.plot(x, y, 'red')<br>
c) plt.plot(x, y, color='red')<br>
d) plt.plot(x, y).color('red')

7. Which function is best suited for creating a scatter plot where each point has a unique size and color?<br>
a) plt.plot<br>
b) plt.scatter<br>
c) plt.errorbar<br>
d) plt.fill_between

8. What does pd.concat([df1, df2], join='inner') do if df1 and df2 have different columns?<br>
a) It keeps all columns from both DataFrames, filling missing values with NaN.<br>
b) It keeps only the columns that are present in both df1 and df2.<br>
c) It raises an error.<br>
d) It keeps only the columns from df1.

9. Which how argument in pd.merge() will result in a union of keys from both DataFrames?<br>
a) 'inner'<br>
b) 'left'<br>
c) 'cross'<br>
d) 'outer'

10. The "split-apply-combine" strategy is central to which Pandas operation?<br>
a) .merge()<br>
b) .concat()<br>
c) .groupby()<br>
d) .describe()

11. For a 2D NumPy array M, what does M.sum(axis=0) return?<br>
a) The sum of every value in M<br>
b) The sum of each column<br>
c) The sum of each row<br>
d) A running total of the values

12. Which code reads the sheet named 'data' from an Excel file into a DataFrame?<br>
a) pd.read_excel('file.xlsx', sheet='data')<br>
b) pd.read_excel('file.xlsx', sheet_name='data')<br>
c) pd.read_csv('file.xlsx', sheet_name='data')<br>
d) pd.read_excel('file.xlsx', header='data')

13. Which Git operation downloads your teammates' latest commits from GitHub into your existing copy of the repository?<br>
a) commit<br>
b) push<br>
c) pull<br>
d) clone

14. What does the s parameter control in ax.scatter()?<br>
a) The style of the marker.<br>
b) The size of the marker.<br>
c) The shadow of the marker.<br>
d) The source data for the marker.

15. To create a legend in Matplotlib for specific lines, what is the recommended approach?<br>
a) Call plt.legend() with a list of string labels.<br>
b) Add a label keyword argument to each .plot() call you want in the legend.<br>
c) Manually draw the legend using plt.text().<br>
d) Create a separate plot just for the legend.

16. What is the result of x[:, np.newaxis] if x is a 1D NumPy array of size 5?<br>
a) A 1D array of size 5.<br>
b) A 2D array with shape (1, 5).<br>
c) A 2D array with shape (5, 1).<br>
d) An error.

17. If df1 and df2 have conflicting column names 'rank', what will pd.merge(df1, df2, on="name") name the columns in the output?<br>
a) 'rank', 'rank_1'<br>
b) 'rank_x', 'rank_y'<br>
c) 'rank_left', 'rank_right'<br>
d) It will raise an error.

18. To place text at the top-right corner of the axes area, regardless of data coordinates, which transform is most appropriate?<br>
a) ax.transData<br>
b) ax.transAxes<br>
c) fig.transFigure<br>
d) ax.transFigure

19. Which method fills each NaN with the last valid value above it in the same column?<br>
a) df.fillna(0)<br>
b) df.dropna()<br>
c) df.ffill()<br>
d) df.bfill()

20. The agent reruns your validation cases after a change, and one case that used to pass now fails. What should you do?<br>
a) Ask the agent to update the expected value to match the new result<br>
b) Delete the case from the spec<br>
c) Tell the agent which case failed and ask it to fix the app<br>
d) Commit the change and fix it later

21. What is the fundamental difference between a Pandas Series and a 1D NumPy array?<br>
a) A Series can only hold strings.<br>
b) A Series has an explicit index.<br>
c) A NumPy array is faster.<br>
d) A Series cannot be sliced.

22. In ax.annotate(), what does the xy parameter specify?<br>
a) The location of the text.<br>
b) The location of the point being annotated.<br>
c) The x and y limits of the axes.<br>
d) The color of the arrow.

23. Which of the following is NOT a valid line style in Matplotlib?<br>
a) '-'<br>
b) '--'<br>
c) '..'<br>
d) ':'

24. Which NumPy function returns the indices that would sort an array?<br>
a) np.sort<br>
b) np.argsort<br>
c) np.argmax<br>
d) np.partition

25. What does df.groupby('Type')['Cost'].sum() return?<br>
a) The total of the Cost column<br>
b) The total Cost for each Type<br>
c) The number of rows of each Type<br>
d) The DataFrame sorted by Type

26. Which command saves a Matplotlib plot and trims whitespace from the edges?<br>
a) fig.save('plot.png', trim=True)<br>
b) fig.savefig('plot.png', tight=True)<br>
c) fig.savefig('plot.png', bbox_inches='tight')<br>
d) fig.export('plot.png', whitespace=False)

27. In pd.read_excel(), what does header=1 signify?<br>
a) Read only the first row.<br>
b) Use the second row (index 1) as the column headers.<br>
c) Skip the first row.<br>
d) Read the file as if it has no header.

28. To publish a single-file web app with GitHub Pages from the root of a repository, the file should be named:<br>
a) app.html<br>
b) main.js<br>
c) index.html<br>
d) README.md

29. To reverse the y-axis in a Matplotlib plot, you can use:<br>
a) plt.ylim(1.2, -1.2)<br>
b) plt.axis('reversed')<br>
c) plt.ylabel.reverse()<br>
d) ax.set_ylim(reverse=True)

30. A DataFrame has daily dates as its index. What does df.resample('M').sum() do?<br>
a) Sorts the rows by month<br>
b) Adds up the values in each month<br>
c) Keeps only the first day of each month<br>
d) Converts the date strings to datetime values

**Short Answer Questions**

1. What is the key difference between a NumPy array slice (a view) and a Python list slice (a copy)? What are the implications of this difference?

2. Explain the concept of a "universal function" (ufunc) in NumPy and why it is important for performance.

3. Describe the two main interfaces for plotting in Matplotlib and a situation where one is preferable to the other.

4. What is the purpose of the loc and iloc indexers in Pandas? Why are they useful?

5. What is the difference between an inner join and an outer join when merging two Pandas DataFrames?

6. Briefly describe the three steps of the "split-apply-combine" strategy used by groupby.

7. How can you create a legend in Matplotlib that represents the size of points in a scatter plot?

8. Explain the purpose of the transform argument in Matplotlib's ax.text() function. Name one of the available transforms besides the default.

9. What is the difference between np.arange() and np.linspace()?

10. Describe the steps of the workflow for building an app with an AI coding agent.

11. How do you convert a 1D NumPy array x into a 2D column vector? Provide two different methods.

12. What is the difference between df.fillna(0) and df.dropna()?

13. If you concatenate two DataFrames that have duplicate indices, what are two ways pd.concat allows you to handle the duplicates?

14. What are the on, left_on, and right_on keywords used for in pd.merge?

15. What does the .describe() method on a Pandas DataFrame return?

16. What is the purpose of plt.colorbar() when used with plt.scatter()?

17. Besides running the validation cases you wrote, how can an agent help you validate an app?

18. What do the fig and ax variables represent after the call fig, ax = plt.subplots()?

19. Why would you convert a date column with pd.to_datetime() and make it the index of a DataFrame?

20. In an ax.annotate call, what is the difference between the xy and xytext parameters?

21. You run python myscript.py in the terminal and get "No such file or directory." What is the most likely cause, and how do you fix it?

22. GitHub Pages can't run a desktop app. How do you share one?

23. What is AGENTS.md, and how do we use it in this class?


---


**Answer Key**

**True/False Answers**

1. False. df.loc[0] selects the row with the explicit index label 0. If the index is not integer-based, this will fail. df.iloc[0] always selects the first row by integer position.

2. False. NumPy array slices are views of the original data, meaning modifications to the slice affect the original array.

3. False. Vectorized operations are significantly faster because they push loops into NumPy's compiled C layer.

4. False. plt.show() is for displaying the plot in an interactive viewer and is not necessary for saving.

5. False. ax.text() uses data coordinates by default (transform=ax.transData).

6. False. pd.merge() can perform inner, outer, left, and right joins using the how parameter.

7. True. df.dropna(axis=1) removes the columns that contain a NaN instead.

8. True. Add a **Platform** section to the spec and describe a desktop window in **Look and feel**. The rest of the process doesn't change.

9. False. np.arange stops before the stop value, so it returns [0 2 4 6 8].

10. False. A GroupBy object uses "lazy evaluation." No computation occurs until an aggregation or other method is called on it.

11. True. Slicing with loc uses the explicit labels and includes the endpoint. Slicing with iloc excludes it.

12. True. plt.plot is more efficient because the marker properties are set once for the entire series, whereas plt.scatter can render each point individually.

13. False. np.vstack stacks rows (axis 0). np.concatenate with axis=1 stacks columns.

14. False. ax.transAxes coordinates are relative to the axes bounding box (0,0 is bottom-left, 1,1 is top-right) and are independent of the data limits.

15. False. ignore_index=True creates a new integer index for the resulting DataFrame, discarding the originals.

**Multiple Choice Answers**

1. c) size

2. b) 10 (np.arange(1, 5) is [1 2 3 4], which stops before 5, and np.sum adds them: 1+2+3+4=10).

3. b) pd.Series([1, 2, 3], index=['a', 'b', 'c'])

4. c) df.iloc[2:5] (iloc uses Python-style slicing, which is exclusive of the endpoint).

5. d) ax

6. c) plt.plot(x, y, color='red')

7. b) plt.scatter

8. b) It keeps only the columns that are present in both df1 and df2.

9. d) 'outer'

10. c) .groupby()

11. b) The sum of each column (axis=0 collapses the rows; axis=1 gives the sum of each row).

12. b) pd.read_excel('file.xlsx', sheet_name='data')

13. c) pull (clone makes the first copy of a repository; pull updates an existing copy)

14. b) The size of the marker.

15. b) Add a label keyword argument to each .plot() call you want in the legend.

16. c) A 2D array with shape (5, 1).

17. b) 'rank_x', 'rank_y'

18. b) ax.transAxes

19. c) df.ffill() (forward fill; df.bfill() uses the next valid value below)

20. c) Tell the agent which case failed and ask it to fix the app. The case passed before the change, so the change broke a calculation that used to work.

21. b) A Series has an explicit index.

22. b) The location of the point being annotated.

23. c) '..' (The dotted style is ':').

24. b) np.argsort

25. b) The total Cost for each Type

26. c) fig.savefig('plot.png', bbox_inches='tight')

27. b) Use the second row (index 1) as the column headers.

28. c) index.html

29. a) plt.ylim(1.2, -1.2) (Reversing the order of the arguments reverses the axis).

30. b) Adds up the values in each month

**Short Answer Answers**

1. A NumPy slice is a view, meaning it is a pointer to the original array's data. Modifying the slice changes the original array. A Python list slice is a copy, creating a new list with a copy of the data. Modifying the list slice does not affect the original list. The implication for NumPy is memory efficiency (no data is duplicated) but requires caution to avoid unintended side effects.

2. A ufunc is a function that performs fast, element-wise operations on NumPy arrays. It's important for performance because it pushes the iterative loop from slow, interpreted Python into fast, pre-compiled C code.

3. The two interfaces are MATLAB-style (state-based) and object-oriented. The MATLAB-style (plt.plot()) is convenient for simple, quick plots. The object-oriented style (ax.plot()) is preferable for more complex plots, such as those with multiple subplots, as it gives explicit control over each plot element.

4. loc selects data based on the explicit index label. iloc selects data based on the implicit, zero-based integer position. They are useful for removing ambiguity, especially when a DataFrame has an integer index, where df[0] could mean the row at position 0 or the row with label 0.

5. An inner join returns only the rows where the key exists in both DataFrames (the intersection). An outer join returns all rows from both DataFrames, placing NaN where data is missing in one of the frames (the union).

6. (1) Split: The DataFrame is broken into smaller DataFrame groups based on the values in a specified key column. (2) Apply: A function (e.g., sum, mean) is applied independently to each of these smaller groups. (3) Combine: The results of the function application on each group are combined back into a new DataFrame or Series.

7. To create a legend for point size, you plot empty lists (plt.scatter([], [], ...)) with the desired marker size (s=area) and a corresponding label. The legend picks up these labeled, "fake" plot objects.

8. The transform argument specifies the coordinate system to use for placing the text. Besides the default ax.transData (data coordinates), other options include ax.transAxes (coordinates relative to the axes bounding box) and fig.transFigure (coordinates relative to the figure).

9. np.arange(start, stop, step) uses a step size and stops before the stop value: np.arange(0, 10, 2) gives [0 2 4 6 8]. np.linspace(start, stop, num) gives a number of evenly spaced values and includes the stop value: np.linspace(0, 1, 5) gives [0. 0.25 0.5 0.75 1.].

10. (1) Set up the project folder, with an AGENTS.md that has the agent keep a prompt log. (2) Write a first draft of the spec describing the purpose, inputs, calculations, outputs, look and feel, a validation case, and what is out of scope. (3) Work through the spec with the agent, with nothing built: the whole spec, then one section at a time, then the whole spec again. (4) Have the agent build the app in stages, starting with a mockup, one stage at a time. (5) Run the app and check for errors. (6) Validate the app against the validation case. (7) Review the changes and have the agent commit after each stage that works. (8) Add features one at a time, working each out with the agent and updating the spec first, then testing and committing after each one. Working in small steps makes it possible to understand what the agent did and to find what broke.

11. Method 1: Reshaping with .reshape(): x.reshape((5, 1)). Method 2: Slicing with np.newaxis: x[:, np.newaxis].

12. df.fillna(0) replaces each NaN with 0 and keeps every row. df.dropna() removes every row that contains a NaN, so the result can have fewer rows.

13. (1) ignore_index=True: This will discard the original indices and create a new, default integer index for the result. (2) keys=['df1', 'df2']: This will create a hierarchical index (MultiIndex) that preserves the original indices under a new, higher-level label.

14. They specify the columns or indices to join on. on is used when the key column has the same name in both DataFrames. left_on and right_on are used when the key column names are different in the left and right DataFrames.

15. The .describe() method returns descriptive statistics for the numerical columns of the DataFrame, including count, mean, standard deviation, min, max, and quartile values.

16. plt.colorbar() displays a color scale bar that shows the mapping between the values passed to the c argument of plt.scatter() and the colors rendered on the plot.

17. It can run the validation cases itself and report a table of expected versus actual values, and rerun them after every change to catch a change that breaks something that used to work. It can also suggest more cases, including edge cases and property checks you might not think of, and work out their expected values from the spec's equations.

18. fig is an instance of plt.Figure, which is the top-level container for all plot elements. ax is an instance of plt.Axes, which is the actual plot area (the box with ticks, labels, etc.) where data is plotted.

19. Dates read from a CSV or Excel file come in as strings. Once they are datetime values in the index, you can select a day or a range of days with loc (df.loc['2022-01-02':'2022-01-05']), resample the data to another frequency such as monthly, and plot against the dates.

20. xy is a tuple (x, y) specifying the coordinate of the point to be annotated. xytext is a tuple (x, y) specifying the coordinate where the annotation text should be placed. An arrow is drawn from xytext to xy.

21. The terminal is in a different folder from the file. Run pwd (or cd by itself in Command Prompt) to see the working directory, then cd into the folder that holds the file. If you're in the right folder, turn on file name extensions and check that the file isn't really named myscript.py.txt.

22. Push the code to a GitHub repository with a README.md that says what the app does, which packages to install, and the command that starts it. Anyone who wants to use it clones the repository and runs it.

23. AGENTS.md is a file at the top of the project that Copilot, Codex, and Claude Code read at the start of every conversation, so anything in it works like an instruction you give every time. We use it to have the agent keep a prompt log in prompts.md (each request, what it changed, and whether it worked) and to set project rules, such as where files go or to commit after each request.


---


## Glossary of Key Terms

| Term | Definition |
| :--- | :--- |
| **Agentic coding** | Building software by directing an AI coding agent, which reads, writes, and runs code across a project, while the programmer writes the spec and reviews and validates the results. |
| **AGENTS.md** | A file at the top of a project that a coding agent reads at the start of every conversation, used for standing instructions such as keeping a prompt log. |
| **Aggregation** | A calculation that summarizes many values with one, such as a sum, mean, or maximum (**np.sum**, **df.mean()**). |
| **ax.annotate()** | A Matplotlib function for creating annotations, which consist of some text and an arrow, with flexible specification options. |
| **ax.text()** | A Matplotlib function to place text at a particular x/y value on the axes. |
| **Axes** | In Matplotlib, the object representing the plot area: a bounding box with ticks, grids, and labels that contains the plot elements. |
| **Clone** | To download a copy of a GitHub repository to your computer for the first time. |
| **Commit** | A saved snapshot of every file in a Git repository, with a message describing what changed. |
| **DataFrame** | The primary two-dimensional, size-mutable, and potentially heterogeneous tabular data structure in Pandas, with labeled axes (rows and columns). |
| **DataFrameGroupBy** | The object returned by a .groupby() operation in Pandas. It is a special view of the DataFrame poised to perform operations on groups but does no actual computation until an aggregation is applied. |
| **dtype** | A NumPy attribute that describes the data type of the elements in an array (e.g., int64, float64). |
| **Figure** | In Matplotlib, the top-level object or container that holds all plot elements like axes, graphics, text, and labels. |
| **Git** | A program that records the history of changes to the files in a project folder. |
| **GitHub Pages** | A free GitHub service that publishes the HTML files in a repository as a web site. |
| **groupby** | A Pandas operation that involves splitting data into groups based on some criteria, applying a function to each group independently, and combining the results into a data structure. |
| **GUI** | Graphical User Interface. The visual elements of a program (buttons, text boxes, etc.) that a user interacts with. |
| **iloc** | An indexer in Pandas for purely integer-location based indexing for selection by position (implicit index). |
| **Index** | The labels for the rows of a Series or DataFrame. Make a column the index with **df.set_index()**. |
| **loc** | An indexer in Pandas for label-based indexing, using the explicit index labels of the Series or DataFrame. |
| **Matplotlib** | A popular and comprehensive mathematical plotting library in Python used for creating static, animated, and interactive visualizations. |
| **Merge conflict** | A situation where two people changed the same lines of a file, so Git cannot combine the changes automatically. |
| **NaN** | Not a Number. The value Pandas uses for a missing or empty entry. |
| **np.concatenate()** | A NumPy function for joining a sequence of arrays along an existing axis. |
| **np.newaxis** | A NumPy utility used to increase the dimension of an existing array by one dimension when used in slicing. |
| **pd.concat()** | A Pandas function for combining Series or DataFrame objects along a particular axis with optional set logic (union or intersection) of the other axes. |
| **pd.merge()** | A Pandas function for combining DataFrame objects using a database-style join operation based on common columns or indices. |
| **pip** | Python's package manager. **pip install numpy** installs a package on your computer. |
| **plt.scatter()** | A Matplotlib function that creates a scatter plot, which is highly flexible as the properties (size, color, etc.) of each individual point can be controlled. |
| **plt.show()** | A Matplotlib command that starts an event loop and opens interactive windows to display all active figure objects. |
| **Prompt log** | A record, kept by the agent in **prompts.md**, of each request, what the agent changed, and whether it worked. |
| **Pull** | To download commits from GitHub into your copy of a repository, such as a teammate's changes. |
| **Push** | To send your commits from your computer to GitHub. |
| **Repository** | A project folder whose history is tracked by Git. |
| **reshape()** | A NumPy method to change the shape of an array without changing its data. |
| **Series** | The primary one-dimensional labeled array data structure in Pandas, capable of holding any data type. |
| **Slicing** | A syntax for accessing subarrays or sub-series/dataframes. In NumPy, slices are views; in Pandas, slicing with explicit indices is inclusive of the endpoint. |
| **Spec** | A written description of what an app should do, including its inputs, calculations or rules, outputs, and how it will be validated. |
| **Split-Apply-Combine** | A pattern for data analysis where data is split into groups, a function is applied to each group, and the results are combined. It is the core concept of Pandas' groupby operation. |
| **Tkinter** | Python's built-in library for building desktop apps with windows, buttons, and other widgets. |
| **Ufunc** | Universal Function. A function that operates on NumPy arrays element by element, such as **np.add** or **np.sin**. Ufuncs are the key to fast, vectorized computation. |
| **Validation** | Checking that an app does what its spec says it should, for example by comparing its results to known answers or confirming that it follows its rules. |
| **Vectorization** | The process of replacing explicit for-loops with array expressions. In NumPy, this is achieved via ufuncs and leads to much faster execution. |
| **View** | In NumPy, a slice of an array that does not have its own data. It is a "view" into the memory of the original array, so modifications to the view will affect the original. |
| **Working directory** | The folder the terminal is in. Commands such as **python myfile.py** look for files there. |
