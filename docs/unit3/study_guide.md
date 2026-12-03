# Unit 3 Final Exam Study Guide

The final exam is comprehensive, but a large share of it covers Unit 3. This guide summarizes Unit 3 and includes a practice quiz with answers and a glossary of key terms.

!!! Note
    This study guide is not exhaustive. Be sure to review the course reading content, in-class exercises, homework assignments, and any additional materials provided by your instructor.

## NumPy

NumPy is Python's library for arrays of numbers. We used it to generate data for plots and to solve for the forces in a truss.

**Arrays and vectorization.** `np.array()` turns a list into an array. Math on an array applies to every value at once: `a + 3` adds 3 to every item and `a + b` adds two arrays item by item, with no loop. This **vectorization** is much faster than a loop. NumPy functions such as `np.sin()` and `np.mean()` also work on whole arrays. The trig functions use radians.

**Sequences.** `np.arange(0, 10, 2)` steps by 2 and stops before 10 (0, 2, 4, 6, 8). `np.linspace(0, 10, 5)` gives 5 evenly spaced values and includes 10. Use `linspace` when you need a set number of points, such as for a smooth plot.

**Rows and columns.** A 2D array is like a table. `data[:, 1]` is the second column, which is how we pulled x and y values out of CSV data.

**Solving equations.** `np.linalg.solve(A, b)` solves the linear system $Ax = b$. For the truss, each row of A held the equilibrium equation for one joint in one direction, x held the unknown member forces and reactions, and b held the loads.

## Matplotlib

Matplotlib is Python's main plotting library. We used it to plot equations, such as shear and moment diagrams, and real data from CSV files, such as streamflow and temperatures.

**Making a plot.** Most of our plots used the simple `plt` interface, where each command adds to the current plot:

```python
plt.plot(dates, highs, label='High')
plt.plot(dates, lows, label='Low')
plt.title('Pasadena Temperatures')
plt.xlabel('Date')
plt.ylabel('Temperature (°F)')
plt.legend()
plt.show()
```

**Choosing a plot type.** A line plot (`plt.plot`) shows change over time or distance, a scatter plot (`plt.scatter`) shows how two variables relate, a bar chart (`plt.bar` or `plt.barh`) compares categories, a pie chart (`plt.pie`) shows parts of a whole, and a histogram (`plt.hist`) shows how values are spread out.

**Making a plot readable.** Add a title, axis labels with units, and a legend when there is more than one line. Gridlines and rotated date labels (`plt.xticks(rotation=45)`) also help, and `plt.annotate()` adds text and an arrow to point out a feature such as a peak.

**Two interfaces.** The `plt` interface works on the current plot and is simplest for a single plot. The object-oriented interface names each plot, as in `fig, ax = plt.subplots(2)`, which makes it easier to put several plots in one figure.

**Plotting data from a file.** `np.genfromtxt()` reads a CSV file as an array of text. Slice out the columns you need and convert them with `.astype(float)` for numbers or `.astype('datetime64')` for dates before you plot them.

**Plotting an equation.** Make x values with `np.linspace()`, calculate y at each one, and plot y against x. For the piecewise shear and moment diagrams, a loop with `if` and `elif` picked the right equation for each part of the beam.

**Saving a plot.** `plt.savefig('plot.png')` saves the figure to a file. Call it before `plt.show()`, which clears the figure.

## Pandas

Pandas is Python's library for tables of data, much like Excel. We used it to read engineering data from Excel files, clean it up, summarize it, and plot it.

**DataFrames and Series.** A **DataFrame** is a table with labeled rows and columns, and each column is a **Series**. The row labels are the **index**. `set_index()` makes a column the index, so you can look up rows by name or date.

**Reading and exploring data.** `pd.read_excel()` reads one sheet of a workbook, and `pd.read_csv()` reads a CSV file. Before you analyze the data, look at it with `head()`, `shape` (the number of rows and columns), and `describe()` (summary statistics).

**Selecting and filtering rows.** `loc` selects rows by label and `iloc` by position. A condition inside the brackets keeps the matching rows, and `&` (and) or `|` (or) combines conditions:

```python
critical_df = bridge_df[bridge_df['Condition'] == 'Critical']
```

**Adding columns.** Calculate a new column from other columns, such as a bridge's age from the year it was built. `apply()` runs your own function on every value in a column, which we used to sort concrete samples into strength categories. `map()` uses a dictionary to replace codes with names, such as borough letters with borough names.

**Counting and grouping.** `value_counts()` counts the rows for each value, such as the bridges in each condition rating. `groupby()` works like an Excel pivot table: it splits the rows into groups and calculates a total, average, or count for each one. For example, this gives the total work hours for each community board:

```python
resurface_df.groupby('Community Board')['duration'].sum()
```

**Missing values.** Pandas shows a missing value as NaN. `fillna()` replaces missing values with a value you choose, and `dropna()` drops the rows that have them.

**Dates.** Dates often arrive as text. `pd.to_datetime()` converts them to dates, and with the dates as the index, you can select a date range or group by year, month, or day of the week.

**Combining tables.** `concat()` stacks tables that have the same columns. `merge()` matches rows from two tables on a shared column, like a lookup in Excel.

**Plotting.** `value_counts().plot(kind='bar')` makes a bar chart straight from Pandas. For more control, pass the columns to Matplotlib.

## Using Python Locally

We moved from Colab to running Python on our own computers, which is how you build programs that other people can install and run.

**Running Python.** Write code in a `.py` file and run the whole file from the terminal with `python myfile.py` (`python3` on most Macs). Install each package once per computer with `pip install`. We used VS Code to write and run code, use Git, and work with the agent.

**The terminal.** The terminal works in one folder at a time, called the **working directory**. `pwd` shows it, `cd` moves to another folder, and `ls` (Mac) or `dir` (Windows) lists the files. "No such file or directory" usually means you're in the wrong folder.

**From notebook to script.** A script runs from top to bottom, with no cells. In the homework, you organized the code into functions, saved the plot with `plt.savefig()`, and asked the user for a value with `input()`.

**Git and GitHub.** A **commit** is a snapshot of your project with a message describing what changed. GitHub stores the **repository** online: you **push** your commits to it, **pull** your teammates' commits from it, and **clone** it to get your first copy. Work in a cycle of change, test, commit, and push. If a change breaks something, discard it and go back to your last commit.

## Agentic Coding

An AI coding agent, such as Copilot, Codex, or Claude Code, reads, writes, and runs code across a whole project. Your job is to decide what the app should do, break the work into steps, and check the results. We built a web app and a desktop app this way, and the final project uses the same process.

**The spec.** `spec.md` describes what the app should do: its purpose, inputs, calculations, outputs, look and feel, validation, and what is out of scope. It serves as the plan. Work through it with the agent, first as a whole and then one section at a time, and tell the agent not to build anything until the spec is done. When the app changes, update the spec.

**Building in stages.** Start with a mockup, then build and test one stage at a time, and add features one at a time. Small steps make it possible to see what the agent did and to find what broke.

**Validation.** Compare the app's results to cases with known answers, such as a hand calculation. The agent can run the cases and report expected versus actual values, rerun them after every change, and suggest more cases.

**Commits and the prompt log.** Review the changes in Source Control and have the agent commit after each step that works. `AGENTS.md` holds instructions that the agent reads at the start of every conversation. We use it to have the agent keep a **prompt log** in `prompts.md` that records each request, what the agent changed, and whether it worked.

**Web and desktop apps.** A web app is a single `index.html` file, published with GitHub Pages. A desktop app is a Python program with its own window, built with Tkinter and shared as a GitHub repository with a README that says how to install and run it. Both use the same process, and the desktop spec adds a Platform section.

**Working on a team.** Pull at the start of every work session and push after every change that works. Agree on who works on what to avoid merge conflicts. If one happens, have the agent explain both versions, and approve its plan before it changes anything.


## Practice Quiz

Sample questions to help you prepare for the final exam. Answers are provided at the end of the quiz.

**True/False Questions**

1. Vectorized NumPy operations are usually much faster than a for loop.

2. NumPy's trig functions expect angles in degrees.

3. `np.arange(0, 10, 2)` includes the value 10.

4. `np.linspace(0, 10, 5)` includes the value 10.

5. A bar chart is the best choice for showing how two measured variables relate to each other.

6. A line's `label` appears on the plot only after you call `plt.legend()`.

7. You should call `plt.show()` before `plt.savefig()`.

8. When you read a CSV file with `np.genfromtxt(..., dtype=str)`, the numbers come in as text and need to be converted before you plot them.

9. `loc` selects rows by their labels, and `iloc` selects rows by their position.

10. `df['Condition'] == 'Critical'` by itself returns only the rows in critical condition.

11. A Pandas `groupby` works much like an Excel pivot table.

12. `df.dropna()` removes every row that contains at least one missing value.

13. Dates read from an Excel or CSV file always arrive as dates, ready to use.

14. `pd.concat()` matches rows from two tables using a shared column.

15. A `.py` file is a plain text file.

16. You need to run `pip install numpy` every time you run a script that uses NumPy.

17. When you work through the spec with an agent, you should let it start building as soon as it understands the app.

18. To turn a web app into a desktop app, you change the spec to describe a desktop app and follow the same process.

19. GitHub Pages can run a Tkinter desktop app.

20. If an agent's change breaks the app, you can discard the change and go back to your last commit.

**Multiple Choice Questions**

1. Which NumPy function solves a system of linear equations?<br>
a) `np.sum`<br>
b) `np.linalg.solve`<br>
c) `np.linspace`<br>
d) `np.mean`

2. In the truss problem, what were we solving for?<br>
a) The angles at each joint<br>
b) The member forces and the reactions<br>
c) The external loads<br>
d) The lengths of the members

3. `a = np.array([1, 2, 3])`. What is `a * 2`?<br>
a) `[1, 2, 3, 1, 2, 3]`<br>
b) `[2, 4, 6]`<br>
c) `12`<br>
d) An error

4. You need 500 evenly spaced x values from 0 to 10 for a smooth plot. Which function fits best?<br>
a) `np.arange`<br>
b) `np.linspace`<br>
c) `np.zeros`<br>
d) `np.random.rand`

5. `data` is a 2D NumPy array. What does `data[:, 1]` select?<br>
a) The second row<br>
b) Every row of the second column<br>
c) The value in row 1, column 1<br>
d) The first two columns

6. You want to compare the number of bridges in each condition rating. Which plot type fits best?<br>
a) Line plot<br>
b) Bar chart<br>
c) Scatter plot<br>
d) Histogram

7. You want to show how concrete strength relates to cement content. Which plot type fits best?<br>
a) Pie chart<br>
b) Bar chart<br>
c) Scatter plot<br>
d) Line plot

8. Which function makes a horizontal bar chart?<br>
a) `plt.bar`<br>
b) `plt.barh`<br>
c) `plt.hist`<br>
d) `plt.pie`

9. You plot three streamflow sites on one graph. What tells the reader which line is which?<br>
a) The title<br>
b) A legend<br>
c) Gridlines<br>
d) The axis labels

10. Which function adds text with an arrow pointing to the peak of a curve?<br>
a) `plt.text`<br>
b) `plt.annotate`<br>
c) `plt.legend`<br>
d) `plt.title`

11. When is the object-oriented interface (`fig, ax = plt.subplots()`) most useful?<br>
a) For any plot with a title<br>
b) To put several plots in one figure<br>
c) For bar charts<br>
d) To save a plot to a file

12. You read a CSV file with `np.genfromtxt(..., dtype=str)`. What should you do to a column of numbers before you plot it?<br>
a) Nothing<br>
b) Convert it with `.astype(float)`<br>
c) Sort it<br>
d) Convert it with `.astype('datetime64')`

13. Which code reads the sheet named 'Bridges' from `highway_data.xlsx`?<br>
a) `pd.read_excel('highway_data.xlsx', sheet='Bridges')`<br>
b) `pd.read_excel('highway_data.xlsx', sheet_name='Bridges')`<br>
c) `pd.read_csv('highway_data.xlsx', sheet_name='Bridges')`<br>
d) `pd.read_excel('Bridges')`

14. Which code keeps only the rows where Condition is 'Critical'?<br>
a) `df['Condition'] == 'Critical'`<br>
b) `df[df['Condition'] == 'Critical']`<br>
c) `df.loc['Critical']`<br>
d) `df.sort_values('Critical')`

15. Which code keeps the rows with more than 1500 vehicles and a congestion level of 'High'?<br>
a) `df[df['Vehicles'] > 1500 and df['Congestion'] == 'High']`<br>
b) `df[(df['Vehicles'] > 1500) & (df['Congestion'] == 'High')]`<br>
c) `df[df['Vehicles'] > 1500, df['Congestion'] == 'High']`<br>
d) `df.loc['Vehicles' > 1500]`

16. You want to know how many intersections have each congestion level. Which method gives you that?<br>
a) `sum()`<br>
b) `value_counts()`<br>
c) `sort_values()`<br>
d) `head()`

17. You wrote a function `categorize_age(days)`. Which code uses it to make a new column?<br>
a) `df['Category'] = categorize_age(df)`<br>
b) `df['Category'] = df['Age'].apply(categorize_age)`<br>
c) `df['Category'] = df.groupby(categorize_age)`<br>
d) `df['Category'] = df['Age'].value_counts(categorize_age)`

18. `names = {'Q': 'Queens', 'B': 'Brooklyn'}`. Which code adds a column with the full borough names?<br>
a) `df['Borough'] = df['Code'].map(names)`<br>
b) `df['Borough'] = df.rename(names)`<br>
c) `df['Borough'] = df['Code'].value_counts(names)`<br>
d) `df['Borough'] = df.groupby(names)`

19. What does `df.groupby('Borough')['Hours'].sum()` return?<br>
a) The total of the Hours column<br>
b) The total hours for each borough<br>
c) The number of rows for each borough<br>
d) The table sorted by borough

20. Which code converts a column of date strings to dates?<br>
a) `df['Date'].astype(str)`<br>
b) `pd.to_datetime(df['Date'])`<br>
c) `df.set_index('Date')`<br>
d) `pd.date(df['Date'])`

21. A DataFrame has dates as its index. Which code selects the rows from 2014 through 2017?<br>
a) `df.loc['2014':'2017']`<br>
b) `df.iloc['2014':'2017']`<br>
c) `df['2014', '2017']`<br>
d) `df.groupby('2014')`

22. Which Pandas operation matches rows from two tables using a shared column, like a lookup in Excel?<br>
a) `concat`<br>
b) `merge`<br>
c) `groupby`<br>
d) `sort_values`

23. Which terminal command shows the folder you are in?<br>
a) `ls`<br>
b) `cd ..`<br>
c) `pwd`<br>
d) `pip`

24. `python myscript.py` says the file doesn't exist. You are in the right folder, and the file shows up as `myscript.py`. What is the most likely cause?<br>
a) Python isn't installed<br>
b) The file is really named `myscript.py.txt`, and the extension is hidden<br>
c) The file is too long<br>
d) You need to `pip install` the file

25. Which Git operation brings your teammates' latest commits into your copy of the repository?<br>
a) commit<br>
b) push<br>
c) pull<br>
d) clone

26. Which file does the agent read at the start of every conversation?<br>
a) `spec.md`<br>
b) `prompts.md`<br>
c) `AGENTS.md`<br>
d) `README.md`

27. Your web app's page is blank. Where do you look for the error?<br>
a) The Source Control panel<br>
b) The browser's developer console<br>
c) `prompts.md`<br>
d) The GitHub Pages settings

28. Your app's answer doesn't match your hand calculation. What should you tell the agent?<br>
a) "The answer is wrong."<br>
b) What you entered, what you expected, what the app showed, and how you got your answer<br>
c) To start over and rebuild the app<br>
d) To delete the validation case

29. The agent reruns your validation cases after a change, and one case that used to pass now fails. What should you do?<br>
a) Ask the agent to change the expected value to match<br>
b) Delete the case from the spec<br>
c) Tell the agent which case failed and ask it to fix the app<br>
d) Commit the change and fix it later

30. To publish a web app with GitHub Pages, the file should be named:<br>
a) app.html<br>
b) main.js<br>
c) index.html<br>
d) README.md

**Short Answer Questions**

1. Why is vectorized NumPy code faster than a for loop?

2. What is the difference between `np.arange()` and `np.linspace()`?

3. How did we set up the truss problem so that NumPy could solve it?

4. How do you plot an equation, such as a shear diagram?

5. What makes a plot easy to read?

6. How do you get x and y values you can plot from a CSV file read with `np.genfromtxt()`?

7. What is the difference between `loc` and `iloc`?

8. How do you keep only the rows of a DataFrame that meet a condition? Give an example.

9. What does `apply()` do? Give an example.

10. Describe what `groupby` does, using an example.

11. What is the difference between `concat` and `merge`?

12. A column has some missing values. What are two ways to handle them, and how do they differ?

13. Why would you convert a date column from text to dates?

14. How is running Python on your own computer different from running it in Colab?

15. Describe the change, test, commit, push cycle. Why do commits matter even more when an agent writes the code?

16. Describe the steps for building an app with an AI coding agent.

17. Why do you tell the agent not to build anything while you work on the spec?

18. Besides running the validation cases you wrote, how can an agent help you validate an app?

19. What is the prompt log, and why do we keep one?

20. GitHub Pages can't run a desktop app. How do you share one?

21. How can a team avoid merge conflicts, and what should you do if one happens?


---


**Answer Key**

**True/False Answers**

1. True.

2. False. They use radians.

3. False. `arange` stops before the stop value, so it gives 0, 2, 4, 6, and 8.

4. True. `linspace` includes the stop value, so it gives 0, 2.5, 5, 7.5, and 10.

5. False. A scatter plot shows how two variables relate. A bar chart compares categories.

6. True.

7. False. Call `plt.savefig()` first. `plt.show()` clears the figure, so saving afterward gives a blank image.

8. True. Convert them with `.astype(float)`.

9. True.

10. False. It gives True or False for each row. Put it inside `df[...]` to keep the True rows.

11. True. Both split the rows into groups and calculate a total, average, or count for each group.

12. True.

13. False. Dates often come in as text and need to be converted with `pd.to_datetime()`.

14. False. `concat` stacks tables. `merge` matches rows on a shared column.

15. True.

16. False. You install a package once per computer.

17. False. Tell the agent not to build anything until the spec is done. An agent that starts too early builds something you haven't finished deciding on.

18. True. You add a Platform section to the spec and describe a desktop window.

19. False. A desktop app runs on the user's own computer. You share it as a GitHub repository.

20. True.

**Multiple Choice Answers**

1. b) `np.linalg.solve`

2. b) The member forces and the reactions

3. b) `[2, 4, 6]`. Multiplying a list by 2 repeats it, but multiplying an array by 2 multiplies each value.

4. b) `np.linspace`, because you choose the number of points.

5. b) Every row of the second column

6. b) Bar chart

7. c) Scatter plot

8. b) `plt.barh`

9. b) A legend

10. b) `plt.annotate`

11. b) To put several plots in one figure

12. b) Convert it with `.astype(float)`

13. b) `pd.read_excel('highway_data.xlsx', sheet_name='Bridges')`

14. b) `df[df['Condition'] == 'Critical']`. Option a only gives True or False for each row.

15. b) `and` doesn't work on whole columns. Use `&`, with each condition in parentheses.

16. b) `value_counts()`

17. b) `df['Category'] = df['Age'].apply(categorize_age)`

18. a) `df['Borough'] = df['Code'].map(names)`

19. b) The total hours for each borough

20. b) `pd.to_datetime(df['Date'])`

21. a) `df.loc['2014':'2017']`

22. b) `merge`

23. c) `pwd`

24. b) The file is really named `myscript.py.txt`. Turn on file name extensions to see the full name.

25. c) pull

26. c) `AGENTS.md`

27. b) The browser's developer console

28. b) What you entered, what you expected, what the app showed, and how you got your answer. Often the agent finds a units problem or a wrong equation from that alone.

29. c) Tell the agent which case failed and ask it to fix the app. The case passed before, so the change broke something that used to work.

30. c) index.html

**Short Answer Answers**

1. A loop handles one value at a time in Python, which is slow. NumPy does the whole operation at once in fast compiled code.

2. `arange` steps by a fixed amount and stops before the end value. `linspace` gives a set number of evenly spaced points and includes the end value.

3. We wrote an equilibrium equation for each joint in the x and y directions. The coefficients of the unknowns went into a matrix, the loads went into a vector, and `np.linalg.solve()` solved for the member forces and reactions.

4. Generate a set of x values along the beam with `np.linspace()`, calculate the shear at each one (using the right equation for each part of the beam), and plot the shear against x.

5. A title, axis labels with units, a legend when there is more than one line, readable tick labels, and annotations for important features.

6. Slice out each column you need, such as `data[:, 1]`, and convert it, with `.astype(float)` for numbers or `.astype('datetime64')` for dates. With `dtype=str`, everything comes in as text.

7. `loc` selects rows by their labels, such as `df.loc['Bob']`. `iloc` selects rows by their position, such as `df.iloc[0]` for the first row.

8. Put a condition inside the brackets: `df[df['Condition'] == 'Critical']` keeps only the rows in critical condition. Combine conditions with `&` or `|`.

9. `apply()` runs a function on every value in a column. In the homework, `df['Age (day)'].apply(categorize_age)` sorted each concrete sample into a strength category based on its age.

10. `groupby` splits the rows into groups and calculates something for each group, like a pivot table. In the homework, we grouped paving jobs by community board and added up the work hours for each one.

11. `concat` stacks tables that have the same columns, such as one year's data on top of another's. `merge` matches rows from two tables on a shared column, like a lookup in Excel.

12. You can fill each missing value with a number, such as 0, using `fillna()`, or drop the rows that have missing values using `dropna()`. Filling keeps every row, and dropping can leave fewer rows.

13. As text, dates can't be sorted by time or selected by range. Once they are dates, you can select a range of dates and group by year, month, or day of the week.

14. In Colab, you run code one cell at a time, and the common packages are already installed. On your own computer, you write code in a `.py` file, run the whole file from the terminal, and install each package once with pip.

15. You make a change, test that it works, commit it, and push it to GitHub. An agent can change many files in seconds. A commit after each step that works lets you see exactly what the agent changed and go back if a change breaks something.

16. Write a spec and work through it with the agent before anything is built. Build the app in stages, starting with a mockup. Check each stage, validate it against cases with known answers, and commit when it works. Then add features one at a time.

17. An agent that starts too early builds something you haven't finished deciding on. Finishing the spec first means the agent builds what you actually want.

18. It can run the validation cases after every change and report expected versus actual values, and it can suggest more cases you might not think of.

19. The prompt log is a file, kept by the agent, that records each request, what the agent changed, and whether it worked. It shows how the app was built.

20. Push the code to a GitHub repository with a README that says what the app does, which packages to install, and how to start it. Anyone who wants to use it clones the repository and runs it.

21. Agree on who works on what, pull at the start of every work session, and push after every change that works. If a conflict happens, have the agent explain both versions and recommend how to combine them, and approve its plan before it changes anything.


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
