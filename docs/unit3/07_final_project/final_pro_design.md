#  Final Project Design

**Purpose:** Choose a problem, then design your app before you build it: set up your team's repository, write the spec, have the agent review it, and plan how you will prove the app's answers are right.

Work with your [team](final_pro_class.md#your-team).

In the homework, you wrote a short spec, had the agent review it, and had the agent build from it. For a project several times larger, the same process needs more care at each step, and a validation plan written before any code. This part covers everything up to the code. [Part 2](final_pro_project.md#building-the-app) covers the build.

## Step 1: Choose a Problem

Your team chooses the problem. We recommend one from your major: civil engineering, construction management, or facilities and property management. You are also free to be creative. Teams have built games and other apps outside their majors, and those work well too if they meet the guidelines below. The best final projects solve a problem someone actually has, and the hardest part of the project is finding one. Spend real time on it before you commit.

**Where to look:**

- **Work you've done by hand.** Think about internships, summer jobs, and other classes. What did you calculate over and over, look up in tables, schedule by hand, or track in a messy spreadsheet?
- **People you know.** Ask a professor, a TA, an engineer, contractor, or property manager you've worked for, or a classmate in another major what they wish they had a tool for.
- **Your surroundings.** Campus, your apartment complex, a construction site you walk past, Utah's water, roads, snow, and earthquakes. What would be useful to measure, map, predict, track, or explain?
- **Businesses you know.** Running a crane rental company, maintaining an apartment complex, tracking equipment on a jobsite, or scheduling crews. What would make the work easier?
- **Things you're curious about.** A good app can also make an idea visible or turn it into a game: how a structure carries load, how water moves through a basin, how a schedule slips.

**Kinds of apps that work well:**

- **Calculators and design tools,** such as sizing a beam, estimating concrete, or comparing bids
- **Simulations,** such as traffic at an intersection or water moving through a basin
- **Maps,** such as snow loads across Utah, building conditions across campus, or active job sites
- **Management tools,** such as scheduling a crane company's fleet, tracking work orders for an apartment complex, or keeping a project budget
- **Games** built around an idea from your field

**What makes a problem a good one:**

- **A real user.** You can name who would use the app and what it helps them do.
- **Substance.** The app does real work for its users, such as calculating, simulating, mapping, scheduling, tracking, or managing something. A page that only shows fixed information isn't enough.
- **Checkable results.** You can name cases where you know what the app should do, so you can show that it works. See [Plan the Validation](#step-5-plan-the-validation).
- **The right size.** Your team can build a working first version in a week and spend the rest of the time improving and validating it. If you can't describe the first version in two sentences, narrow the problem.

Before you go on, describe your problem to a TA or the instructor in a few sentences and get their approval. They will help you scale it up or down.

## Step 2: Set Up the Team Repository

Your whole team works in one GitHub repository, for the design and for the build. You set it up once, and after that the agent handles almost all of the Git work.

### Write the Team's Rules

You have used `AGENTS.md` since the web apps section to have the agent keep your prompt log. In a team, it does more: everyone's agent reads the same file, so put your team's rules there and every agent follows them, whichever agent each person uses. (Codex reads it only when it starts, so restart it after you change the file.) Start with rules like these, and add your own as you go:

```markdown
- Read spec.md before making any change.
- Pull before starting work, and push after every change that passes validation.
- Units are US customary; label every number shown to the user.
- Rerun the validation cases in spec.md after every change.

## Prompt Logging (REQUIRED)

This is a graded student project. Every student keeps an individual prompt log
so their work can be assessed separately. You MUST maintain it on every turn.

### Identify the student
1. Run `git config user.name` and `git config user.email` to find out who you
   are working for. If that is empty or ambiguous, ask the user for their
   GitHub username before doing anything else.
2. The student's log file is `prompt-logs/<github-username>.md`. Create the
   file (and folder) if it doesn't exist.

### What to log
For EVERY user prompt, append one entry to that student's log file:

## <YYYY-MM-DD HH:MM> (local time)
**Prompt:**
> <the user's prompt, verbatim, unedited>

**Summary of response:** <1-3 sentences on what you did or answered>
**Files changed:** <list of files created/modified/deleted, or "none">

### Rules
- Log the prompt verbatim. Do not paraphrase, shorten, or "clean up" what the
  user wrote.
- Append only. Never edit, reorder, or delete existing entries.
- Only write to the current student's log file. Never modify another
  student's log.
- Log every prompt, including questions, clarifications, and follow-ups, even
  if you made no code changes.
- Add the log entry in the same turn as the work, so it is included in the
  same commit as the changes it describes.
- If a prompt contains secrets (API keys, passwords, tokens), replace them
  with `[REDACTED]` and note that you did so.
- Do not skip logging because a task is small or you are asked to be quick.
  If the user asks you not to log a prompt, tell them that logging is
  required by the course.
```

### Share the Repository

1. Choose one person to be the **owner**. The owner makes a folder named for your app, such as `crane_scheduler` (use underscores, not spaces). The folder name becomes the repository's name on GitHub, and for a web app, part of its GitHub Pages address. The owner opens the folder in VS Code, creates `AGENTS.md` with your team's rules, and asks the agent:

    !!! prompt "Prompt"
        Initialize a Git repository here, commit AGENTS.md, and publish it to GitHub as a public repository.

2. The owner opens the repository on GitHub, goes to **Settings → Collaborators**, and adds each teammate by GitHub username.
3. Each teammate accepts the invitation from their email or GitHub notifications, then clones the repository, the same way you cloned Alien Invasion in [Using Python Locally](../04_local_python/local_py_class.md#exercise-3-clone-and-run-a-game):
    1. On the repository's page on GitHub, click the green **Code** button and copy the URL.
    2. In VS Code, choose **File → New Window**. On the Welcome tab, click **Clone Git Repository**.
    3. Paste the URL and press Enter.
    4. Choose your class folder as the location. When VS Code offers to open the cloned repository, click **Open**.
    5. If a Restricted Mode banner appears, click **Manage**, then click **Trust**.

### Every Work Session

From now until the end of the project, start every work session by getting your teammates' latest work:

!!! prompt "Prompt"
    Pull the latest changes from GitHub and summarize what my teammates changed since my last session.

Work the way you have all along: one change at a time, checked before you move on. When a change is done, share it:

!!! prompt "Prompt"
    Commit these changes and push them to GitHub.

Push soon after each change instead of at the end of the day. The longer you wait, the more likely you and a teammate have changed the same lines.

### When Two People Change the Same Lines

If you and a teammate change the same lines, Git can't tell which version to keep. This is called a **merge conflict**, and it shows up when you pull or push.

The best way to handle merge conflicts is to avoid them. Coordinate so that two people aren't changing the same part of the project at the same time. Agree on who is working on what before each work session, split the work by feature or by file, and tell your teammates when you start and finish something. If two of you need to change the same file, such as `spec.md`, take turns: pull before you start, and push as soon as you finish.

If a conflict happens anyway, don't try to untangle it by hand. Ask the agent:

!!! prompt "Prompt"
    There is a merge conflict. Explain what my version and my teammate's version each do, and recommend how to combine them. Don't change anything until I approve.

Read its explanation. If the two versions do different things that both matter, check with your teammate before you approve. Then have the agent resolve the conflict, rerun the validation cases (once you have code), commit, and push.

## Step 3: Write the Spec

As a team, start with an outline of your idea in `spec.md`. Use the sections you have used all along (Purpose, Inputs, Calculations, Outputs, and Out of scope), plus these:

- **Users:** Who will use the app, and what do they already know?
- **Screens:** What the user sees first, what they click, and what happens. A photo of a paper sketch is fine.
- **Platform and structure:** A web app (a single `index.html` file on GitHub Pages) or a desktop app (a Python app built with Tkinter, CustomTkinter, or PySide6 and started with `python app.py`), and the files the project will have.

Each section can start as a rough list. If your app schedules, tracks, or follows rules instead of calculating, put those rules under Calculations.

!!! warning "Everyone works on the spec"
    `spec.md` is the first thing your team builds together, and the commit history is how we see who built it. Every team member should write part of the spec and **commit and push their own work** from their own GitHub account. A spec with one person's name on every commit will lose teamwork points, even if the team talked it through together.

    Commit and push often, in small pieces, rather than saving everything for the end. If two of you edit the same part of the spec at once, you will get a merge conflict. Don't untangle it by hand, and don't start over: your agent can read both versions, explain the difference, and combine them. See [When Two People Change the Same Lines](#when-two-people-change-the-same-lines).

## Step 4: Have the Agent Review the Design

Before any code is written, ask the agent to critique your spec:

!!! prompt "Prompt"
    Read spec.md and review the design. Don't write any code. Point out any problems and suggest improvements.

Read the review as a team and decide which suggestions to take and which to ignore/delete. Iterate until you are happy with the spec. Then commit and push it.

## Step 5: Plan the Validation

**Validation** means checking that the app does what the spec says it should. A **validation case** is a set of inputs or actions, together with what the app should do with them. What a case looks like depends on the app:

- **Calculations and designs:** inputs and the correct answer, from a textbook example, a design manual, a previous homework, or published data
- **Schedules, budgets, and trackers:** a small, realistic set of data, and the schedule, totals, or warnings the app should produce from it
- **Maps and data viewers:** a known place or record, and what the app should show for it
- **Games and simulations:** a situation, and what the rules in your spec say should happen next

The agent is good at finding cases worth testing. Ask it to draft the plan:

!!! prompt "Prompt"
    Read spec.md. Don't write any code. Add a Validation plan section with one or more validation cases for each main feature, plus property checks and edge cases. For each case, say where the expected result comes from.

- **Property checks** are rules that should hold no matter what the user does, such as totals matching the items listed, saving and reopening giving back the same data, a map and a table showing the same records, or a player never walking through a wall.
- **Edge cases** are unusual inputs or actions, and what the app should do with each: a blank or missing value, a number that is negative or far too large, a duplicate entry, a file in the wrong format, no internet connection, or a user who clicks things in an unexpected order.

Read the plan as a team, check each expected result against its source, and change anything you disagree with. Once the app runs, the agent can run every case and report what the app did compared with what the plan says it should do.

## Step 6: Plan the Teamwork

Everyone on the team works on the app. That is the point of sharing a Git repository: you all push to the same place, and because each of you is signed in to VS Code with your own GitHub account, the history shows who made each change. Graders will check the commit history and the prompt log to see that every team member prompted and committed throughout the project.

Add a **Team workflow** section to the spec that says who is responsible for which features and other parts of the project.

---

# Turning In/Rubric

Only one team member needs to turn in the design. Upload `spec.md` to Learning Suite, and paste your team repository's GitHub address in the submission comments.

|                                    **Item**                                     | **Amount** |
|:-------------------------------------------------------------------------------:|:----------:|
|  Spec: Purpose, Users, Inputs, Calculations, Outputs, Screens, Out of scope     |     10     |
|                 Design review: suggestions and team decisions                   |     6      |
|      Validation plan: validation cases with sources, property checks, edge cases |  10     |
|                  Platform, structure, and team workflow                         |     4      |
|                 <div style="text-align: right">**Total**</div>                  |   **30**   |

---

The following is not a part of the rubric, but specifies how you can lose points.

|          **Reasons for Points Lost**          |    **Amount**     |  
|:---------------------------------------------:|:-----------------:|
|           File uploaded incorrectly           |       -10%        |
|           Turned in late (per week)           | -10% (up to -50%) |
