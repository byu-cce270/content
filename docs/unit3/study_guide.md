# Unit 3 Final Exam Study Guide

The final exam is comprehensive, but a large share of it covers Unit 3. This guide summarizes Unit 3 and includes a practice quiz with answers and a glossary of key terms.

!!! Note
    This study guide is not exhaustive. Be sure to review the course reading content, in-class exercises, homework assignments, and any additional materials provided by your instructor.

## Core Concepts Summary

### NumPy

NumPy arrays hold numbers and let you do math on a whole array at once. In class, adding two arrays of a million numbers was about 400 times faster with NumPy than with a for loop.

* **Lists and arrays**: `np.array(my_list)` turns a list into an array. You access and slice an array the same way as a list.
* **Vectorization**: `a + b`, `a * 3`, and `np.sin(a)` work on every element, with no loop. `np.mean()`, `np.max()`, and `np.sum()` summarize an array with one number. NumPy's trig functions use radians, so convert degrees first (`deg * np.pi / 180`).
* **Making sequences**: `np.arange(0, 10, 2)` steps by 2 and stops before 10, giving `[0 2 4 6 8]`. `np.linspace(0, 10, 5)` gives 5 evenly spaced values and includes 10, which makes it the usual choice for the x values of a plot. `np.zeros()`, `np.ones()`, and `np.random.rand()` make arrays of zeros, ones, or random numbers.
* **2D arrays**: A 2D array has rows and columns. `data[:, 1]` is the second column, which is how we pulled the x and y values out of CSV data for plotting.
* **Solving equations**: Write a system of linear equations as $Ax = b$, where A holds the coefficients, x the unknowns, and b the knowns. `np.linalg.solve(A, b)` returns x. We used it to find the member forces and reactions in a truss, with one equation for each joint in each direction.

### Matplotlib

Matplotlib turns arrays and DataFrame columns into plots. We mostly used the simple `plt` interface:

```python
plt.plot(dates, highs, label='High')
plt.plot(dates, lows, label='Low')
plt.title('Pasadena Temperatures, 2013-2014')
plt.xlabel('Date')
plt.ylabel('Temperature (°F)')
plt.legend()
plt.grid(True)
plt.show()
```

* **Plot types**: `plt.plot` (line), `plt.scatter`, `plt.bar` and `plt.barh` (vertical and horizontal bars), `plt.pie`, and `plt.hist`. `plt.fill_between` shades the area under a curve.
* **Readable plots**: Add a title, axis labels with units, a legend when there is more than one line, and gridlines. Use colors and markers that tell the lines apart, and rotate crowded date labels with `plt.xticks(rotation=45)`.
* **Annotations**: `plt.annotate()` adds text with an arrow pointing to a point, such as the peak of a curve.
* **Two interfaces**: The `plt` commands act on the current plot. The object-oriented interface (`fig, ax = plt.subplots(2)`, then `ax[0].plot(...)` and `ax[1].plot(...)`) names each plot, which makes it easier to put several plots in one figure.
* **Data from a CSV file**: `np.genfromtxt()` read our CSV files into an array of strings. We sliced out each column and converted it with `.astype(float)` for numbers or `.astype('datetime64')` for dates.
* **Plotting a function**: For a shear or moment diagram, make the x values with `np.linspace(0, L, 500)`, compute y for every x (a loop with `if`/`elif` handles a piecewise function), and plot y against x.
* **Saving**: `plt.savefig('plot.png')` saves the figure to a file. Call it before `plt.show()`.

### Pandas

Pandas holds a table of data, like an Excel sheet, in a **DataFrame**. Each column is a **Series**. Most of our Pandas work followed the same pattern: read a file, look at it, clean it up, filter or group it, and plot the result.

* **Reading data**: `pd.read_excel('file.xlsx', sheet_name='Bridges')` reads one sheet of a workbook, and `pd.read_csv()` reads a CSV file. You can also build a DataFrame from a dictionary of lists.
* **Looking at the data**: `df.head()`, `df.tail()`, `df.shape` (the number of rows and columns), `df.describe()` (summary statistics), and `df['Borough'].unique()`.
* **The index**: The index labels the rows. `df.set_index('Name')` makes a column the index. `df.loc['Bob']` selects a row by its label, and `df.iloc[0]` selects a row by its position.
* **Filtering**: `df[df['Condition'] == 'Critical']` keeps the rows that match. Combine conditions with `&` (and) or `|` (or), and put each condition in parentheses.
* **New columns**: Calculate a column from other columns, as in `df['Age'] = 2026 - df['Year Built']`, or run your own function on every value with `df['Age'].apply(categorize_age)`. `df['Code'].map(names)` uses a dictionary to replace codes with names, such as `'Q'` with `'Queens'`.
* **Counting and sorting**: `df['Rating'].value_counts()` counts the rows for each value. `df.sort_values('Age')` sorts the rows, and `df.rename(columns={...})` renames columns.
* **Plotting**: Plot straight from Pandas, as in `df['Rating'].value_counts().plot(kind='bar')`, or pass columns to Matplotlib, as in `plt.scatter(df['Cement'], df['Strength'])`. Seaborn makes some plots, such as box plots, in one line.
* **Missing values**: Pandas marks a missing value as NaN. `df.isna()` finds them, `df.fillna(0)` replaces them, `df.dropna()` removes the rows that have them, and `df.ffill()` fills each one with the last value above it.
* **Dates**: Dates often come in as text. `pd.to_datetime(df['Date'])` converts them to dates. With the dates as the index, you can select a range of dates (`df.loc['2014':'2017']`) and pull out the year, month, or day of the week to group by.
* **Grouping**: `groupby` works like an Excel pivot table. It splits the rows into groups, calculates something for each group, and combines the results. `df.groupby('Borough')['Hours'].sum()` totals the hours for each borough. Group by a list of columns to get subgroups, and use `.agg()` with a dictionary to do several calculations at once.
* **Combining tables**: `pd.concat([df1, df2], ignore_index=True)` stacks two tables with the same columns. `pd.merge(df1, df2, on='Site')` lines up the rows of two tables that share a key column, like a lookup in Excel.

### Using Python Locally

* **Python on your computer**: Write code in a `.py` file and run the whole file from the terminal with `python myfile.py` (`python3` on most Macs). Install each package once per computer with `pip install numpy pandas matplotlib`. We use VS Code to edit, run, and commit code and to work with the agent.
* **The terminal**: Commands act on the folder the terminal is in, called the working directory. `pwd` shows it, `cd folder` moves into a folder, `cd ..` moves up one, and `ls` (Mac) or `dir` (Windows) lists the files. "No such file or directory" usually means you are in the wrong folder.
* **Notebook to script**: In the homework, you turned notebook code into a script, with a function for each task, a main program that calls them, `plt.savefig()` to save the plot, and `input()` to ask the user for a value.
* **Git and GitHub**: A **commit** saves a snapshot of the project with a message saying what changed. **Push** sends your commits to GitHub, **pull** brings down commits made somewhere else, and **clone** downloads a copy of a repository for the first time. Work in the cycle **change, test, commit, push**. If a change breaks something, discard it and you are back at your last commit.

### Agentic Coding

An AI coding agent (Copilot, Codex, or Claude Code) reads, writes, and runs code across a whole project. You manage the process: you decide what the app should do, check what the agent builds, and keep a record of the work.

* **The spec**: `spec.md` describes the app, with Purpose, Inputs, Calculations, Outputs, Look and feel, Validation, and Out of scope, and it serves as the plan. Work through it with the agent, with nothing built, before any code is written.
* **Build in stages**: Start with a mockup, then build and test one stage at a time, and add features one at a time. Small steps make it easy to see what the agent did and to find what broke. When you change the app, update the spec too.
* **Validate**: Compare the app's results to cases whose answers you know. The agent can run the validation cases, report expected versus actual values, rerun them after every change, and suggest more cases.
* **Commit after each step that works**: Review the changes in Source Control and have the agent commit them.
* **AGENTS.md and the prompt log**: The agent reads `AGENTS.md` at the start of every conversation. We use it to have the agent log each request in `prompts.md`, with what you asked, what it changed, and whether it worked.
* **Web apps**: One `index.html` file holds the page (HTML), its look (CSS), and its behavior (JavaScript). GitHub Pages publishes it from a public repository.
* **Desktop apps**: A Python app with its own window, built with Tkinter. Use the same process, with a Platform section in the spec. Share it as a GitHub repository with a README that says how to install and run it.
* **Working on a team**: Pull at the start of every work session and push after every change that works. Agree on who works on what to avoid merge conflicts. If one happens, have the agent explain both versions and approve its plan before it changes anything.


## Practice Quiz

Sample questions to help you prepare for the final exam. Answers are provided at the end of the quiz.

**True/False Questions**

1. NumPy can add two arrays element by element without a loop.

2. `np.sin()` and `np.cos()` expect angles in degrees.

3. `np.arange(0, 10, 2)` includes the value 10.

4. To save a plot to a file, call `plt.show()` first and then `plt.savefig()`.

5. `df.loc` selects rows by their index labels, and `df.iloc` selects rows by position.

6. A Pandas `groupby` works much like an Excel pivot table.

7. Dates read from an Excel or CSV file always arrive as dates, ready to use.

8. `df.dropna()` removes every row that contains at least one NaN.

9. When you work through the spec with an agent, you should let it start building as soon as it understands the app.

10. To turn a web app into a desktop app, you change the spec to describe a desktop app and follow the same process.

11. GitHub Pages can run a Tkinter desktop app.

12. If an agent's change breaks the app, you can discard the change and go back to your last commit.

**Multiple Choice Questions**

1. Which code solves the system of equations $Ax = b$?<br>
a) `np.solve(A, b)`<br>
b) `np.linalg.solve(A, b)`<br>
c) `A / b`<br>
d) `np.sum(A * b)`

2. In the truss problem, what does x hold in $Ax = b$?<br>
a) The angles at each joint<br>
b) The member forces and reactions we are solving for<br>
c) The external loads<br>
d) The coefficients of the equations

3. Which code gives exactly 5 evenly spaced values from 0 to 1, including 1?<br>
a) `np.arange(0, 1, 5)`<br>
b) `np.linspace(0, 1, 5)`<br>
c) `np.zeros(5)`<br>
d) `np.random.rand(5)`

4. `data` is a 2D NumPy array. What does `data[:, 1]` select?<br>
a) The second row<br>
b) Every row of the second column<br>
c) The value in row 1, column 1<br>
d) The first two columns

5. You read a CSV file with `np.genfromtxt(..., dtype=str)`. What should you do to a column of numbers before you plot it?<br>
a) Nothing<br>
b) Convert it with `.astype(float)`<br>
c) Sort it<br>
d) Convert it with `.astype('datetime64')`

6. Which function makes a horizontal bar chart?<br>
a) `plt.bar`<br>
b) `plt.barh`<br>
c) `plt.hist`<br>
d) `plt.pie`

7. You plot three lines, each with a `label=` argument. Which command shows the labels on the plot?<br>
a) `plt.title()`<br>
b) `plt.legend()`<br>
c) `plt.grid()`<br>
d) `plt.xlabel()`

8. Which function adds text with an arrow pointing to the peak of a curve?<br>
a) `plt.text`<br>
b) `plt.annotate`<br>
c) `plt.legend`<br>
d) `plt.title`

9. Why would you use `fig, ax = plt.subplots(2)`?<br>
a) It runs faster<br>
b) To put two plots in one figure, each with its own axes<br>
c) Bar charts require it<br>
d) It saves the figure automatically

10. Which code reads the sheet named 'Bridges' from `highway_data.xlsx`?<br>
a) `pd.read_excel('highway_data.xlsx', sheet='Bridges')`<br>
b) `pd.read_excel('highway_data.xlsx', sheet_name='Bridges')`<br>
c) `pd.read_csv('highway_data.xlsx', sheet_name='Bridges')`<br>
d) `pd.read_excel('Bridges')`

11. Which code keeps only the rows where Condition is 'Critical'?<br>
a) `df['Condition'] == 'Critical'`<br>
b) `df[df['Condition'] == 'Critical']`<br>
c) `df.loc['Critical']`<br>
d) `df.sort_values('Critical')`

12. Which code keeps the rows with more than 1500 vehicles and a congestion level of 'High'?<br>
a) `df[df['Vehicles'] > 1500 and df['Congestion'] == 'High']`<br>
b) `df[(df['Vehicles'] > 1500) & (df['Congestion'] == 'High')]`<br>
c) `df[df['Vehicles'] > 1500, df['Congestion'] == 'High']`<br>
d) `df.loc['Vehicles' > 1500]`

13. Which code counts how many rows have each value in the Rating column?<br>
a) `df['Rating'].count()`<br>
b) `df['Rating'].value_counts()`<br>
c) `df['Rating'].sum()`<br>
d) `df['Rating'].unique()`

14. You wrote a function `categorize_age(days)`. Which code uses it to make a new column?<br>
a) `df['Category'] = categorize_age(df)`<br>
b) `df['Category'] = df['Age'].apply(categorize_age)`<br>
c) `df['Category'] = df.groupby(categorize_age)`<br>
d) `df['Category'] = df['Age'].value_counts(categorize_age)`

15. `names = {'Q': 'Queens', 'B': 'Brooklyn'}`. Which code adds a column with the full borough names?<br>
a) `df['Borough'] = df['Code'].map(names)`<br>
b) `df['Borough'] = df.rename(names)`<br>
c) `df['Borough'] = df['Code'].value_counts(names)`<br>
d) `df['Borough'] = df.groupby(names)`

16. What does `df.groupby('Borough')['Hours'].sum()` return?<br>
a) The total of the Hours column<br>
b) The total hours for each borough<br>
c) The number of rows for each borough<br>
d) The DataFrame sorted by borough

17. Which code converts a column of date strings to dates?<br>
a) `df['Date'].astype(str)`<br>
b) `pd.to_datetime(df['Date'])`<br>
c) `df.set_index('Date')`<br>
d) `pd.date(df['Date'])`

18. Two DataFrames have the same columns, one for 2023 and one for 2024. Which code combines them into one table?<br>
a) `pd.concat([df_2023, df_2024], ignore_index=True)`<br>
b) `df_2023.groupby(df_2024)`<br>
c) `df_2023 + df_2024`<br>
d) `df_2023.map(df_2024)`

19. Which Git operation brings your teammates' latest commits from GitHub into your copy of the repository?<br>
a) commit<br>
b) push<br>
c) pull<br>
d) clone

20. To publish a web app with GitHub Pages, the file should be named:<br>
a) app.html<br>
b) main.js<br>
c) index.html<br>
d) README.md

21. The agent reruns your validation cases after a change, and one case that used to pass now fails. What should you do?<br>
a) Ask the agent to update the expected value to match the new result<br>
b) Delete the case from the spec<br>
c) Tell the agent which case failed and ask it to fix the app<br>
d) Commit the change and fix it later

**Short Answer Questions**

1. Why is vectorized NumPy code faster than a for loop? Give an example of a vectorized operation.

2. What is the difference between `np.arange()` and `np.linspace()`? When would you use `np.linspace()`?

3. How did we set up the truss problem so that NumPy could solve it?

4. How do you plot a piecewise function, such as a shear diagram?

5. What makes a plot easy to read? List at least four things to include.

6. What is the difference between `df.loc` and `df.iloc`?

7. Why would you convert a date column with `pd.to_datetime()` and make it the index?

8. Describe what `groupby` does, using an example.

9. What is the difference between `df.fillna(0)` and `df.dropna()`?

10. Describe the steps for building an app with an AI coding agent.

11. Besides running the validation cases you wrote, how can an agent help you validate an app?

12. What are `AGENTS.md` and the prompt log, and why do we keep a prompt log?

13. You run `python myscript.py` in the terminal and get "No such file or directory." What is the most likely cause, and how do you fix it?

14. GitHub Pages can't run a desktop app. How do you share one?


---


**Answer Key**

**True/False Answers**

1. True. `a + b` adds the arrays element by element.

2. False. They use radians. Convert degrees with `deg * np.pi / 180`.

3. False. `np.arange` stops before the stop value, so it returns `[0 2 4 6 8]`.

4. False. Call `plt.savefig()` before `plt.show()`. Once the plot is shown, the figure is cleared, and saving it afterward gives a blank image.

5. True.

6. True. Both split the rows into groups and calculate a total, average, or count for each group.

7. False. Dates often come in as text. Convert them with `pd.to_datetime()`.

8. True.

9. False. Tell the agent not to build anything until the spec is complete. An agent that starts too early builds something you haven't finished deciding on.

10. True. Add a Platform section to the spec and describe a desktop window. The rest of the process is the same.

11. False. A desktop app runs on the user's own computer. Share it as a GitHub repository with a README.

12. True.

**Multiple Choice Answers**

1. b) `np.linalg.solve(A, b)`

2. b) The member forces and reactions we are solving for. A holds the coefficients and b holds the loads.

3. b) `np.linspace(0, 1, 5)`

4. b) Every row of the second column

5. b) Convert it with `.astype(float)`

6. b) `plt.barh`

7. b) `plt.legend()`

8. b) `plt.annotate`

9. b) To put two plots in one figure, each with its own axes

10. b) `pd.read_excel('highway_data.xlsx', sheet_name='Bridges')`

11. b) `df[df['Condition'] == 'Critical']`. Option a gives True or False for each row; putting it inside `df[...]` keeps the True rows.

12. b) `and` doesn't work on whole columns. Use `&`, with each condition in parentheses.

13. b) `df['Rating'].value_counts()`

14. b) `df['Category'] = df['Age'].apply(categorize_age)`

15. a) `df['Borough'] = df['Code'].map(names)`

16. b) The total hours for each borough

17. b) `pd.to_datetime(df['Date'])`

18. a) `pd.concat([df_2023, df_2024], ignore_index=True)`

19. c) pull (clone makes the first copy of a repository; pull updates a copy you already have)

20. c) index.html

21. c) Tell the agent which case failed and ask it to fix the app. The case passed before the change, so the change broke something that used to work.

**Short Answer Answers**

1. A Python loop handles one element at a time and checks each value's type as it goes. NumPy runs the whole operation in fast compiled code. In class, adding two arrays of a million numbers took about 1.5 ms with `a + b` and about 600 ms with a loop. Other examples are `a * 3` and `np.sin(a)`.

2. `np.arange(start, stop, step)` uses a step size and stops before the stop value. `np.linspace(start, stop, num)` gives a set number of evenly spaced values and includes the stop value. Use `np.linspace()` when you want a set number of points, such as 500 x values for a smooth plot.

3. We summed the forces in x and y at each joint, which gave one equation for each joint in each direction. The coefficients of the unknowns went into matrix A, with one row per equation and one column per unknown, and the known loads went into b. `np.linalg.solve(A, b)` returned x, the member forces and reactions. The angles had to be converted to radians first. Putting the code in a function made it easy to rerun with different angles and loads.

4. Make the x values with `x = np.linspace(0, L, 500)` and an array of zeros the same size with `V = np.zeros_like(x)`. Loop over the x values, use `if`/`elif` to pick the equation for that part of the beam, and store each result in V. Then plot with `plt.plot(x, V)` and add labels.

5. A title, axis labels with units, a legend when there is more than one line, gridlines, colors or markers that tell the lines apart, readable tick labels (rotated if they crowd), and annotations for important points.

6. `df.loc` selects rows by their index labels, such as `df.loc['Bob']`. `df.iloc` selects rows by position, such as `df.iloc[0]` for the first row.

7. Dates often come in as text, so Pandas can't sort them by time, select ranges of them, or pull out the month or day of the week. After `pd.to_datetime()`, and with the dates as the index, you can select a range with `df.loc['2014':'2017']`, group by month or day of the week, and plot against the dates.

8. `groupby` splits the rows into groups by the values in a column, calculates something for each group, and combines the results into a new table. For example, `df.groupby('Community Board')['duration'].sum()` gives the total work hours for each community board.

9. `df.fillna(0)` replaces each NaN with 0 and keeps every row. `df.dropna()` removes every row that contains a NaN, so the result can have fewer rows.

10. Write a first draft of the spec. Work through it with the agent, with nothing built: the whole spec, then one section at a time. Have the agent build the app in stages, starting with a mockup. Run each stage, check for errors, validate it against cases with known answers, and commit when it works. Then add features one at a time, updating the spec first. Working in small steps makes it possible to understand what the agent did and to find what broke.

11. It can run the validation cases itself and report a table of expected versus actual values, and rerun them after every change to catch a change that breaks something that used to work. It can also suggest more cases, including edge cases you might not think of, and work out their expected values.

12. `AGENTS.md` is a file at the top of the project that the agent reads at the start of every conversation, so anything in it works like an instruction you give every time. We use it to have the agent keep a prompt log in `prompts.md`, with each request, what the agent changed, and whether it worked. The log is a record of how the app was built, and graders use it with the commit history to see that you planned, built in steps, and checked your results.

13. The terminal is in a different folder from the file. Run `pwd` to see which folder you are in, then `cd` into the folder that holds the file. If you are in the right folder, check that the file isn't really named `myscript.py.txt`.

14. Push the code to a GitHub repository with a `README.md` that says what the app does, which packages to install, and the command that starts it. Anyone who wants to use it clones the repository and runs it.


---


## Glossary of Key Terms

| Term | Definition |
| :--- | :--- |
| **Agentic coding** | Building software by directing an AI coding agent, which reads, writes, and runs code across a project, while you write the spec and check the results. |
| **AGENTS.md** | A file at the top of a project that the agent reads at the start of every conversation, used for standing instructions such as keeping a prompt log. |
| **Array** | NumPy's container for numbers. Math on an array applies to every element at once. |
| **Clone** | To download a copy of a GitHub repository to your computer for the first time. |
| **Commit** | A saved snapshot of every file in a Git repository, with a message describing what changed. |
| **DataFrame** | A Pandas table of data with labeled rows and columns, like a sheet in Excel. |
| **GitHub Pages** | A free GitHub service that publishes the HTML files in a repository as a web site. |
| **groupby** | A Pandas operation that splits rows into groups, calculates something for each group, and combines the results, like an Excel pivot table. |
| **Index** | The labels for the rows of a Pandas Series or DataFrame. |
| **loc and iloc** | Pandas tools for selecting rows: `loc` by label and `iloc` by position. |
| **Merge conflict** | What happens when two people change the same lines of a file, so Git can't combine the changes on its own. |
| **NaN** | Not a Number. The value Pandas uses for a missing entry. |
| **pip** | Python's package installer. `pip install numpy` installs NumPy on your computer. |
| **Prompt log** | A record, kept by the agent in `prompts.md`, of each request, what the agent changed, and whether it worked. |
| **Pull** | To bring commits from GitHub into your copy of a repository, such as a teammate's changes. |
| **Push** | To send your commits from your computer to GitHub. |
| **Repository** | A project folder whose history is tracked by Git. |
| **Series** | A single column of data in Pandas, with an index. |
| **Spec** | A written description of what an app should do, including its inputs, calculations or rules, outputs, and how it will be validated. |
| **Terminal** | A window where you type commands to run programs, install packages, and move between folders. |
| **Tkinter** | Python's built-in library for building desktop apps with windows, buttons, and other controls. |
| **Validation** | Checking that an app does what its spec says it should, for example by comparing its results to known answers. |
| **Vectorization** | Doing math on a whole array at once instead of looping over its elements, which is much faster. |
| **Working directory** | The folder the terminal is in. Commands such as `python myfile.py` look for files there. |
