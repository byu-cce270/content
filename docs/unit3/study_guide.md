# Unit 3 Final Exam Study Guide

The final exam is comprehensive, but a large share of it covers Unit 3. This guide summarizes Unit 3 and includes a practice quiz with answers and a glossary of key terms.

!!! Note
    This study guide is not exhaustive. Be sure to review the course reading content, in-class exercises, homework assignments, and any additional materials provided by your instructor.

## Core Concepts Summary

### NumPy

NumPy is Python's library for working with arrays of numbers. An array looks like a list, but it is built for math: you can do arithmetic on a whole array in one step, and NumPy comes with the math, statistics, and linear algebra functions that engineering calculations need. We used it to generate data for plots and to solve for the forces in a truss.

#### Arrays and Vectorization

`np.array()` turns a list into an array, and you access the items and slices of an array the same way you do with a list.

Math is where arrays differ from lists. Adding 3 to every item in a list takes a loop, but with an array, `a + 3` does it in one step, and `a + b` adds two arrays item by item. This is called **vectorization**. Vectorized code is shorter and much faster, because NumPy does the work in compiled code instead of running Python one item at a time. In class, adding two arrays of a million numbers took about 1.5 milliseconds with NumPy and about 600 milliseconds with a loop.

NumPy's functions work the same way. `np.sin(a)` takes the sine of every value in `a`, and `np.mean(a)`, `np.max(a)`, and `np.sum(a)` summarize the whole array with one number. The trig functions use radians, so convert angles in degrees by multiplying by `np.pi / 180`.

#### Creating Sequences

You often need a sequence of numbers, such as the x values for a plot. `np.arange(start, stop, step)` steps by a fixed amount and stops before the stop value, so `np.arange(0, 10, 2)` gives 0, 2, 4, 6, and 8. `np.linspace(start, stop, num)` gives a set number of evenly spaced values and includes the stop value, so `np.linspace(0, 10, 5)` gives 0, 2.5, 5, 7.5, and 10. Use `linspace` when you care how many points you get, such as 500 points for a smooth curve. NumPy can also make arrays of zeros, ones, or random numbers, which are handy as starting points or test data.

#### Rows and Columns

An array can have rows and columns, like a table. `data[2, 1]` is the value in row 2, column 1 (counting from 0), and `data[:, 1]` is the whole second column. We used this to pull the x and y values out of CSV data before plotting them.

#### Solving Systems of Equations

Many engineering problems come down to a set of linear equations that must be solved together. In matrix form, the equations are $Ax = b$, where A holds the coefficients, x holds the unknowns, and b holds the known values. `np.linalg.solve(A, b)` returns x.

We used this to analyze a truss. Summing the forces in the x and y directions at each joint (the method of joints) gives one equation for each joint in each direction. Each row of A holds the coefficients of one equation, with a column for each unknown member force and reaction, and b holds the loads. Putting the setup in a function let us solve the truss again for different angles and loads.

### Matplotlib

Matplotlib is Python's main plotting library. It plots arrays and DataFrame columns as line plots, scatter plots, bar charts, pie charts, and histograms. We used it to plot equations, such as shear and moment diagrams, and real data from CSV files, such as streamflow, temperature, and traffic counts.

#### Making a Plot

Most of our plots used the simple `plt` interface, where each command adds to the current plot:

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

Each `plt.plot()` call adds a line, and each line's `label` shows up in the legend. `plt.show()` displays the finished plot.

#### Choosing a Plot Type

Pick the plot that fits the question. A line plot (`plt.plot`) shows how a value changes over time or distance, such as streamflow over a month. A scatter plot (`plt.scatter`) shows how two variables relate, such as concrete strength and cement content. A bar chart (`plt.bar`, or `plt.barh` for horizontal bars) compares categories, such as construction spending by type. A pie chart (`plt.pie`) shows the parts of a whole, and a histogram (`plt.hist`) shows how values are spread out.

#### Making a Plot Readable

Give every plot a title, label both axes with units, and add a legend when there is more than one line, so the plot makes sense to someone who didn't make it. Gridlines make values easier to read, and rotating crowded date labels with `plt.xticks(rotation=45)` keeps them from overlapping. An annotation (`plt.annotate()`) puts text and an arrow on a point of interest, such as the peak dissolved oxygen in Utah Lake, and `plt.fill_between()` shades the area under a curve.

#### Two Interfaces

The `plt` interface above acts on whatever plot is current, which keeps simple plots simple. The object-oriented interface gives each plot a name instead: `fig, ax = plt.subplots(2)` makes a figure with two plots, and `ax[0].plot(...)` and `ax[1].plot(...)` draw on each one. That makes it the better choice when one figure holds several plots.

#### Plotting Data from a File

In class and in the homework, we read CSV files with `np.genfromtxt()`, which loads the whole file as an array of text. From there, slice out the columns you need and convert them, with `.astype(float)` for numbers and `.astype('datetime64')` for dates. Without the conversion, Matplotlib treats the values as text labels and can't place them on a numeric or time scale.

#### Plotting an Equation

To plot an equation, make an array of x values, calculate y at each one, and plot y against x. For the shear and moment diagrams, `np.linspace(0, L, 500)` made 500 points along the beam. Shear is a piecewise function, with a different equation for each part of the beam, so we looped over the x values and used `if` and `elif` to pick the right equation at each point.

#### Saving a Plot

`plt.savefig('plot.png')` saves the figure as an image file. Call it before `plt.show()`, because the figure is cleared once it's shown.

### Pandas

Pandas is Python's library for working with tables of data, much as you would in Excel. We used it to read engineering data from Excel files, clean it up, answer questions about it, and plot the results: which bridges are in critical condition, how many hours of paving each community board got, and how pavement ratings vary by borough. Most Pandas work follows the same steps: read the data, look at it, clean it up, select or summarize what you need, and plot it.

#### DataFrames and Series

A **DataFrame** is a table with labeled rows and columns, and each column is a **Series**. The row labels are called the **index**. By default the index is just 0, 1, 2, and so on, but `set_index()` can make any column the index, which is useful when you want to look up rows by name or by date.

#### Reading and Exploring Data

Most of our data came from Excel workbooks. `pd.read_excel()` reads one sheet into a DataFrame, so a workbook with three sheets becomes three DataFrames, and `pd.read_csv()` does the same for a CSV file. Before you analyze anything, look at what you loaded: `head()` shows the first few rows, `shape` tells you how many rows and columns there are, and `describe()` gives summary statistics for each numeric column.

#### Selecting and Filtering Rows

`loc` and `iloc` pick out rows by where they are. `loc` uses the row labels and `iloc` uses the position, so `df.loc['Bob']` finds Bob's row and `df.iloc[0]` gets the first row.

More often, you want the rows that meet a condition. A condition inside the brackets keeps the matching rows:

```python
critical_df = bridge_df[bridge_df['Condition'] == 'Critical']
```

You can combine conditions with `&` (and) or `|` (or), as we did to find intersections with more than 1500 vehicles and high congestion.

#### Adding Columns

You can calculate a new column from other columns, the way we computed each bridge's age from the year it was built. When the new value depends on a decision, write a function and use `apply()` to run it on every value in a column. That's how we sorted concrete samples into strength categories by age. To replace codes with names, such as borough letters with borough names, put the pairs in a dictionary and use `map()`.

#### Counting and Grouping

`value_counts()` counts how many rows have each value, such as the number of bridges in each condition rating, and the result is ready to plot as a bar or pie chart.

`groupby()` works like an Excel pivot table. It splits the rows into groups, calculates something for each group, and combines the results into a new table. Grouping the paving jobs by community board and adding up the hours gives the total work hours for each board:

```python
resurface_df.groupby('Community Board')['duration'].sum()
```

#### Missing Values and Dates

Pandas shows a missing value as NaN, and you need to deal with missing values before you calculate. `fillna()` fills them with a value you choose, and `dropna()` drops the rows that have them.

Dates usually arrive as text, which Pandas can't sort by time or group by month. `pd.to_datetime()` converts them to real dates. With the dates as the index, you can select a range of dates and pull out the year, month, or day of the week to group by, as we did to find which day of the week had the most accidents.

#### Combining Tables

`concat()` stacks tables that have the same columns, such as one year's data on top of another's. `merge()` matches up rows from two tables that share a column, the way a lookup does in Excel.

#### Plotting

Pandas can plot directly: `value_counts().plot(kind='bar')` turns a count into a bar chart in one line. For more control over the plot, pass the columns to Matplotlib.

### Using Python Locally

In Colab, Python runs on Google's computers, one notebook cell at a time. For the rest of the unit, we ran Python on our own computers, which is how you build programs and apps that other people can install and run.

#### Running Python on Your Computer

On your own computer, you write code in a `.py` file, which is a plain text file, and run the whole file from the terminal with `python myfile.py` (`python3` on most Macs). Colab comes with NumPy, Pandas, and Matplotlib installed, but on your computer you install each package once with `pip install`. We used VS Code to write and run code, track changes with Git, and work with the coding agent.

#### The Terminal

The terminal lets you run programs and manage files by typing commands. It always works in one folder, called the **working directory**, and commands look for files there. `pwd` shows which folder you're in, `cd` moves to another folder, and `ls` (Mac) or `dir` (Windows) lists the files. When Python says "No such file or directory," you're usually in the wrong folder.

#### From Notebook to Script

A script runs from top to bottom on its own, with no cells. In the homework, you turned notebook code into a script: you put each task in a function and called the functions from a main program, saved the plot to a file with `plt.savefig()`, and asked the user for a value with `input()`.

#### Git and GitHub

Git keeps a history of your project. Each time you reach a good stopping point, you make a **commit**, a snapshot of every file with a short message describing what changed. GitHub stores a copy of the project, called a **repository**, online. You **push** your commits to GitHub to back them up and share them, **pull** to get the commits your teammates made, and **clone** a repository to download your first copy.

Work in a cycle: make a change, test it, commit, and push. Git matters even more when an agent writes the code, because an agent can change a dozen files in seconds. Git shows exactly what it changed, and if the change broke something, you can discard it and go back to your last commit.

### Agentic Coding

An AI coding agent, such as Copilot, Codex, or Claude Code, can read, write, and run code across a whole project. With an agent writing the code, your job is to decide what the app should do, break the work into steps, and check the results. We built a web app and a desktop app this way, and the final project uses the same process.

#### The Spec

Every app starts with a spec, a file named `spec.md` that describes what the app should do: its purpose, inputs, calculations, outputs, look and feel, how it will be validated, and what is out of scope. The spec serves as the plan for the whole project.

Before anything is built, you work through the spec with the agent. First have it read the whole spec and point out what is missing or unclear, then go through it one section at a time, then have it check the whole spec again. Tell the agent not to build anything yet, because an agent that starts too early builds something you haven't finished deciding on. When you change the app later, update the spec too, so it always describes the app.

#### Building in Stages

Build the app in stages, starting with a mockup that shows the layout with made-up numbers, then one stage at a time. Check and commit each stage before starting the next, and once the basic app works, add features one at a time. Small steps make it possible to understand what the agent did and to find what broke when something goes wrong.

#### Validation

An app that looks polished and gives wrong answers is worse than no app at all, because people will believe it. Validate the app by comparing its results to cases whose answers you know, such as a hand calculation. The agent can help: it can run the validation cases and report a table of expected versus actual values, rerun them after every change to catch a change that breaks something that used to work, and suggest more cases, including edge cases you might not think of.

#### Commits and the Prompt Log

Review the agent's changes in VS Code's Source Control panel, and have the agent commit after each step that works. A file named `AGENTS.md` at the top of the project holds standing instructions that the agent reads at the start of every conversation. We use it to have the agent keep a **prompt log** in `prompts.md`, recording each request, what the agent changed, and whether it worked. Together with the commit history, the prompt log shows how the app was built.

#### Web Apps and Desktop Apps

A web app is a single `index.html` file that holds the page's content (HTML), its look (CSS), and its behavior (JavaScript). GitHub Pages publishes it from a public repository, so anyone can use it in a browser.

A desktop app runs in its own window on the user's computer. Ours were Python programs built with Tkinter, which comes with Python. The process is the same as for a web app, with a Platform section in the spec that says the app is a Python desktop app. GitHub Pages can't run a desktop app, so you share it as a GitHub repository with a README that says how to install and run it.

#### Working on a Team

On the final project, the whole team works in one repository. Pull at the start of every work session so you have everyone's latest work, and push after every change that works. A merge conflict happens when two people change the same lines, so agree on who works on what. If one happens anyway, have the agent explain both versions and recommend how to combine them, and approve its plan before it changes anything.


## Practice Quiz

Sample questions to help you prepare for the final exam. Answers are provided at the end of the quiz.

**True/False Questions**

1. Vectorized NumPy operations are usually much faster than a for loop.

2. NumPy's trig functions expect angles in degrees.

3. `np.arange(0, 10, 2)` includes the value 10.

4. A bar chart is the best choice for showing how two measured variables relate to each other.

5. `loc` selects rows by their labels, and `iloc` selects rows by their position.

6. A Pandas `groupby` works much like an Excel pivot table.

7. Dates read from an Excel or CSV file always arrive as dates, ready to use.

8. When you work through the spec with an agent, you should let it start building as soon as it understands the app.

9. To turn a web app into a desktop app, you change the spec to describe a desktop app and follow the same process.

10. GitHub Pages can run a Tkinter desktop app.

11. If an agent's change breaks the app, you can discard the change and go back to your last commit.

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

3. You need 500 evenly spaced x values from 0 to 10 for a smooth plot. Which function fits best?<br>
a) `np.arange`<br>
b) `np.linspace`<br>
c) `np.zeros`<br>
d) `np.random.rand`

4. You want to compare the number of bridges in each condition rating. Which plot type fits best?<br>
a) Line plot<br>
b) Bar chart<br>
c) Scatter plot<br>
d) Histogram

5. You plot three streamflow sites on one graph. What tells the reader which line is which?<br>
a) The title<br>
b) A legend<br>
c) Gridlines<br>
d) The axis labels

6. When is the object-oriented interface (`fig, ax = plt.subplots()`) most useful?<br>
a) For any plot with a title<br>
b) To put several plots in one figure<br>
c) For bar charts<br>
d) To save a plot to a file

7. Which code keeps only the rows where Condition is 'Critical'?<br>
a) `df['Condition'] == 'Critical'`<br>
b) `df[df['Condition'] == 'Critical']`<br>
c) `df.loc['Critical']`<br>
d) `df.sort_values('Critical')`

8. You want to know how many intersections have each congestion level. Which method gives you that?<br>
a) `sum()`<br>
b) `value_counts()`<br>
c) `sort_values()`<br>
d) `head()`

9. What does `df.groupby('Borough')['Hours'].sum()` return?<br>
a) The total of the Hours column<br>
b) The total hours for each borough<br>
c) The number of rows for each borough<br>
d) The table sorted by borough

10. Which Pandas operation matches rows from two tables using a shared column, like a lookup in Excel?<br>
a) `concat`<br>
b) `merge`<br>
c) `groupby`<br>
d) `sort_values`

11. Which Git operation brings your teammates' latest commits into your copy of the repository?<br>
a) commit<br>
b) push<br>
c) pull<br>
d) clone

12. To publish a web app with GitHub Pages, the file should be named:<br>
a) app.html<br>
b) main.js<br>
c) index.html<br>
d) README.md

13. The agent reruns your validation cases after a change, and one case that used to pass now fails. What should you do?<br>
a) Ask the agent to change the expected value to match<br>
b) Delete the case from the spec<br>
c) Tell the agent which case failed and ask it to fix the app<br>
d) Commit the change and fix it later

**Short Answer Questions**

1. Why is vectorized NumPy code faster than a for loop?

2. What is the difference between `np.arange()` and `np.linspace()`?

3. How did we set up the truss problem so that NumPy could solve it?

4. How do you plot an equation, such as a shear diagram?

5. What makes a plot easy to read?

6. Why would you convert a date column from text to dates?

7. Describe what `groupby` does, using an example.

8. A column has some missing values. What are two ways to handle them, and how do they differ?

9. Describe the steps for building an app with an AI coding agent.

10. Besides running the validation cases you wrote, how can an agent help you validate an app?

11. What is the prompt log, and why do we keep one?

12. You run your script and get "No such file or directory." What is the most likely cause?


---


**Answer Key**

**True/False Answers**

1. True.

2. False. They use radians.

3. False. `arange` stops before the stop value, so it gives 0, 2, 4, 6, and 8.

4. False. A scatter plot shows how two variables relate. A bar chart compares categories.

5. True.

6. True. Both split the rows into groups and calculate a total, average, or count for each group.

7. False. Dates often come in as text and need to be converted.

8. False. Tell the agent not to build anything until the spec is done. An agent that starts too early builds something you haven't finished deciding on.

9. True. You add a Platform section to the spec and describe a desktop window.

10. False. A desktop app runs on the user's own computer. You share it as a GitHub repository.

11. True.

**Multiple Choice Answers**

1. b) `np.linalg.solve`

2. b) The member forces and the reactions

3. b) `np.linspace`, because you choose the number of points.

4. b) Bar chart

5. b) A legend

6. b) To put several plots in one figure

7. b) `df[df['Condition'] == 'Critical']`. Option a only gives True or False for each row.

8. b) `value_counts()`

9. b) The total hours for each borough

10. b) `merge`

11. c) pull

12. c) index.html

13. c) Tell the agent which case failed and ask it to fix the app. The case passed before, so the change broke something that used to work.

**Short Answer Answers**

1. A loop handles one value at a time in Python, which is slow. NumPy does the whole operation at once in fast compiled code.

2. `arange` steps by a fixed amount and stops before the end value. `linspace` gives a set number of evenly spaced points and includes the end value.

3. We wrote an equilibrium equation for each joint in the x and y directions. The coefficients of the unknowns went into a matrix, the loads went into a vector, and NumPy solved for the member forces and reactions.

4. Generate a set of x values along the beam, calculate the shear at each one (using the right equation for each part of the beam), and plot the shear against x.

5. A title, axis labels with units, a legend when there is more than one line, readable tick labels, and annotations for important features.

6. As text, dates can't be sorted by time or selected by range. Once they are dates, you can select a range of dates and group by year, month, or day of the week.

7. `groupby` splits the rows into groups and calculates something for each group, like a pivot table. In the homework, we grouped paving jobs by community board and added up the work hours for each one.

8. You can fill each missing value with a number, such as 0, or drop the rows that have missing values. Filling keeps every row; dropping can leave fewer rows.

9. Write a spec and work through it with the agent before anything is built. Build the app in stages, starting with a mockup. Check each stage, validate it against cases with known answers, and commit when it works. Then add features one at a time.

10. It can run the validation cases after every change and report expected versus actual values, and it can suggest more cases you might not think of.

11. The prompt log is a file, kept by the agent, that records each request, what the agent changed, and whether it worked. It shows how the app was built.

12. The terminal is in a different folder from the file.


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
