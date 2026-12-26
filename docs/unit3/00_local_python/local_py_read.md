# Reading: Using Python Locally

---

So far in this class, you have written all of your Python in Google Colab, which runs Python in the cloud and comes with most packages already installed. Later in Unit 3, you will use AI coding agents to build a web application and a desktop application, and you will do your final project the same way. Those tools run on your own computer. You will still use Colab for NumPy, Matplotlib, and Pandas, but you are setting up your computer now so there is time to fix any problems. This section gets you set up:

- Python, VS Code, and Git installed on your laptop
- Enough of the command line to move around and run a program
- A GitHub account, which you will use to store your code and publish your web apps
- GitHub Copilot, the AI coding agent you will use at the end of the semester

Create your GitHub account before class, because you will sign in to it at the start of class. Apply for the free Copilot student license as soon as you can, because approval can take up to two weeks. The steps are in [Your GitHub Account and Copilot](#your-github-account-and-copilot) below. If you did this at the end of Unit 2, you are already done.

## Basic Concepts

**Running Python locally**

In Colab, Python is already installed and you run code one cell at a time. On your own computer, you install Python yourself, write your code in a file that ends in `.py`, and run the whole file at once from a terminal:

![mycode.png](images/mycode.png)

```bash
python mycode.py
```

```bash
Hello World!
```

A `.py` file is a plain text file (sometimes called an ASCII file). It holds only characters, with none of the fonts or formatting a Word document stores, so it is the same kind of file Notepad makes. What makes it a Python file is the `.py` at the end of its name. Windows gives plain text files a `.txt` ending by default.

!!! warning "Turn on file name extensions"
    Windows and macOS hide the ending of file names by default. If you create a text file and rename it `mycode.py`, you may actually get `mycode.py.txt`, which shows up as `mycode.py`. It looks right, but it is a text file, and `python mycode.py` will say it can't find the file. Turn on file name extensions so you always see the full name:

    - **Windows 11:** In File Explorer, click **View → Show → File name extensions**. On Windows 10, check **File name extensions** on the **View** tab.
    - **Mac:** In Finder, choose **Finder → Settings** (**Preferences** on older versions), click **Advanced**, and check **Show all filename extensions**.

    ![The File Explorer View menu with Show, File name extensions highlighted](images/windows_file_extensions.png)

**Installing Python**

Colab runs Python on Google's computers, so you never had to install it. On your own computer, Python is a program you download and install, just like VS Code or Excel. You only do this once per computer. The step-by-step instructions for Windows and Mac are in the [Setup Guide](#setup-guide) below.

**Installing packages**

Colab comes with numpy, pandas, matplotlib, and most other packages we use in this class. Locally, you install each package yourself with **pip**, Python's package manager:

```bash
pip install numpy pandas matplotlib
```

You only need to install a package once per computer.

**Using an IDE**

You could write Python in any text editor, but an Integrated Development Environment (IDE) makes it much easier. An IDE has a file browser, a code editor with syntax highlighting and error checking, a built-in terminal, and AI tools. We will use [Visual Studio Code (VS Code)](https://code.visualstudio.com/), which is free and is the most widely used IDE for Python. VS Code can also open `.ipynb` notebooks, so you can still run your Colab notebooks locally.

**Git and GitHub**

**Git** is a program that keeps a history of the changes in a project folder. Each time you reach a good stopping point, you make a **commit**, which is a saved snapshot of every file in the folder along with a short message describing what changed. If you break something later, you can see exactly what changed and go back to any earlier commit. A project folder tracked by Git is called a **repository** (or **repo**).

**GitHub** is a website that stores copies of Git repositories online. You **push** your commits from your laptop to GitHub to back them up and share them, and you **clone** someone else's repository to download a copy. GitHub can also host a web page straight from a repository, which you will use in the next section to put your web app online.

Git matters even more when you work with an AI agent. An agent can change a dozen files in a few seconds. Git shows you exactly what it changed, and if the change broke something, you can throw it away and go back to your last commit.

## Setup Guide

Follow the section for your operating system. If you get stuck, bring your laptop to class or to TA office hours.

---

### 🪟 Windows

#### 1. Install Python

1. Go to [python.org/downloads](https://www.python.org/downloads/)
2. Click **Download Python 3.x.x** (the big yellow button). **If the yellow button says "Download Python Install Manager", click the hyperlink below it that says "get the standalone installer for Python 3.x.x"**
3. Run the installer
4. ⚠️ **Important:** Check the box that says **"Add Python to PATH"** before clicking Install
5. Click **Install Now**
6. Verify it worked. Open **Command Prompt** (search "cmd" in the Start menu) and type:

```
python --version
```

You should see something like **Python 3.15.1**

#### 2. Install VS Code

1. Go to [code.visualstudio.com](https://code.visualstudio.com/)
2. Click **Download for Windows**
3. Run the installer. The defaults are fine.
4. When prompted, check the **"Add to PATH"** and **"Open with Code"** options
5. Open VS Code and install the **Python extension**:

   - Click the Extensions icon on the left sidebar (or press **Ctrl+Shift+X**)
   - Search for **Python** (by Microsoft)
   - Click **Install**

#### 3. Install Git

1. Go to [git-scm.com/download/win](https://git-scm.com/download/win)
2. Download and run the installer
3. All default options are fine. Keep clicking **Next**.
4. Verify it worked. Open a new Command Prompt and type:

```
git --version
```

#### 4. Install Packages with pip

In Command Prompt, install the packages we will use in Unit 3:

```
pip install numpy pandas matplotlib
```

---

### 🍎 Mac

#### 1. Install Python

1. Go to [python.org/downloads](https://www.python.org/downloads/)
2. Click **Download Python 3.x.x** (the big yellow button)
3. Open the downloaded **.pkg** file and follow the installer steps
4. Verify it worked. Open **Terminal** (press **Cmd+Space** and search "Terminal") and type:

```
python3 --version
```

You should see something like **Python 3.15.1**

**Note:** On a Mac, the commands are usually `python3` and `pip3` rather than `python` and `pip`. Wherever this class says `python` or `pip`, use `python3` or `pip3` if the shorter version gives an error.

**Note:** Your Mac may prompt you to install **Xcode Command Line Tools** the first time you run `python3` or `git`. Click **Install** and wait for it to finish. You can also install them yourself with:

```
xcode-select --install
```

#### 2. Install VS Code

1. Go to [code.visualstudio.com](https://code.visualstudio.com/)
2. Click **Download for Mac**
3. Open the downloaded **.zip**, then drag **Visual Studio Code** to your **Applications** folder
4. Open VS Code, then install the **Python extension**:

   - Click the Extensions icon on the left sidebar (or press **Cmd+Shift+X**)
   - Search for **Python** (by Microsoft)
   - Click **Install**

#### 3. Install Git

Git may already be installed on your Mac. Check by typing this in Terminal:

```
git --version
```

If it is not installed, you will be prompted to install **Xcode Command Line Tools**. Click **Install** and Git comes with them.

#### 4. Install Packages with pip

In Terminal, install the packages we will use in Unit 3:

```
pip3 install numpy pandas matplotlib
```

**Note:** If you get `pip3: command not found`, Python is not on your PATH. Run this in Terminal, replacing `3.15` with your installed Python version:

```
echo 'export PATH="/Library/Frameworks/Python.framework/Versions/3.15/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Then try `pip3 install numpy pandas matplotlib` again.

---

## The Command Line

The **terminal** (called **Command Prompt** or **PowerShell** on Windows) lets you control your computer by typing commands. You will use it to run Python programs, install packages, and run AI coding agents. VS Code has a terminal built in: choose **Terminal → New Terminal** and it opens at the bottom of the window, already inside your project folder.

At any moment, the terminal is "in" one folder, called the **working directory**. Commands act on that folder unless you tell them otherwise. These are the commands you will use most:

| What it does                           | Mac                  | Windows              |
|:---------------------------------------|:---------------------|:---------------------|
| Show which folder you are in           | `pwd`                | `pwd`                |
| List the files in this folder          | `ls`                 | `dir`                |
| Move into a folder                     | `cd foldername`      | `cd foldername`      |
| Move up one folder                     | `cd ..`              | `cd ..`              |
| Make a new folder                      | `mkdir foldername`   | `mkdir foldername`   |
| Run a Python program                   | `python3 myfile.py`  | `python myfile.py`   |
| Install a package                      | `pip3 install name`  | `pip install name`   |
| Stop a program that is running         | **Ctrl+C**           | **Ctrl+C**           |

!!! note "Command Prompt vs. PowerShell on Windows"
    Windows has two terminals, **PowerShell** and **Command Prompt**. The VS Code terminal uses PowerShell by default, and every command in the table works there. If the prompt starts with `PS`, such as `PS C:\Users\you\Documents\cce270>`, you are in PowerShell.

    In Command Prompt, `pwd` doesn't work. Type `cd` by itself instead, with nothing after it, and Command Prompt prints the folder you are in. The other commands in the table work the same in both.

Two habits will save you a lot of trouble:

- **Press Tab to finish a file or folder name.** Type `cd Doc` and press Tab, and the terminal fills in `Documents`. This also avoids typos.
- **Read the error message.** If Python says `No such file or directory`, you are usually in the wrong folder. Run `pwd` to check where you are.

### Running Your First Script in VS Code

1. Make a folder for this class somewhere easy to find, such as `Documents/cce270`
2. In VS Code, choose **File → Open Folder** and open that folder
3. Choose **File → New File** and name it **hello.py**
4. Type:

    ```python
    name = input("What is your name? ")
    print(f"Hello, {name}!")
    ```

5. Save the file with **Ctrl+S** (**Cmd+S** on a Mac) or **File → Save**. A dot on the file's tab means it has unsaved changes. Python runs the saved file, so if you forget to save, it runs an old or empty version.
6. Open the terminal (**Terminal → New Terminal**) and run:

    ```
    python hello.py
    ```

You can also click the **▷ Run** button in the top-right corner of the editor, which runs the same command for you.

## Your GitHub Account and Copilot

### 1. Create a GitHub account and apply for Copilot

GitHub Copilot is free for verified students. GitHub reviews each application, which usually takes a few days and can take up to two weeks. Follow the steps in order, because an application can be rejected if Steps 1 to 3 are incomplete. Do Step 1 before class. Steps 2 to 4 are part of the homework.

**Step 1: Create a GitHub account**

1. Go to [github.com](https://github.com/) and click **Sign up**. Use your **@byu.edu** email address.
2. Choose your username with care. It appears in the address of every web page you publish from GitHub, and many engineers use their GitHub profile as part of their résumé.
3. Open the email from GitHub and verify your address.

If you already have a GitHub account, keep it. Add your @byu.edu address under **Settings → Emails** and verify it.

!!! warning "Four things to check before you apply"
    GitHub's own application page does not mention these, but we have tested it: applications without them are rejected, and applications with them are accepted. Before you click **Start an application**, make sure all four are true:

    1. Your **@byu.edu email** is on your account and verified (Step 1).
    2. **Two-factor authentication** is turned on (Step 2).
    3. Your **name** on GitHub matches the name BYU has for you (Step 3).
    4. Your **billing information** is filled in — name and address, no credit card (Step 3).

**Step 2: Turn on two-factor authentication**

1. Install an authenticator app on your phone, such as Google Authenticator or Microsoft Authenticator.
2. On GitHub, click your profile picture, then go to **Settings → Password and authentication**.
3. Click **Enable two-factor authentication**.
4. Scan the QR code with the app, and enter the six-digit code it shows.
5. Click **Download** to save your recovery codes, and keep the file somewhere safe. If you lose your phone, these codes are how you get back into your account.
6. Click **I have saved my recovery codes**.

**Step 3: Add your name and billing information**

Your name on GitHub has to match the name BYU has on record for you — the same name that appears on your BYU ID and on whatever document you upload in Step 4. This is the step that catches people out:

- Use your full legal name, not a nickname. If BYU has you as "David," don't put "Dave."
- Include your middle name or initial if it appears on your ID.
- Look at your BYU ID while you type it rather than going from memory.

1. Go to **Settings → Public profile**, enter your name in the **Name** box, and click **Update profile**.
2. Go to **Settings → Billing & Licensing → Payment information**.
3. Add your first name, last name, and address.

!!! danger "Do not enter a credit card"
    GitHub asks for billing information, but everything you are applying for is free. Enter your first name, last name, and address only. Leave the payment method empty — you do not need a credit card, and you should not add one.

**Step 4: Apply for student benefits**

Before you start, have your BYU ID with you and turn off any VPN. Apply from campus if you can, because GitHub checks your location.

1. Go to [github.com/settings/education/benefits](https://github.com/settings/education/benefits) and click **Start an application**.
2. Select your @byu.edu email and **Brigham Young University**.
3. Allow your browser to share your location and use your camera when it asks.
4. When asked for proof, upload a picture of your BYU ID. Your full name, Brigham Young University, and the expiration date must all be easy to read, because GitHub needs to see a date. A class schedule, transcript, or enrollment verification letter also works.
5. Click **Submit application**.
6. Take a screenshot showing that your application was submitted. You will show it to a TA for [the homework](local_py_hw.md).

**Step 5: Turn on Copilot after you are approved**

Approval alone doesn't turn Copilot on. GitHub will email you when you are approved, and the benefit can take several more days to finish applying to your account. Then:

1. Go to [github.com/settings/education/benefits](https://github.com/settings/education/benefits).
2. Under **Free GitHub developer resources for students and teachers**, click **Learn more**.
3. Follow the prompts to activate **Copilot Student**.

If your account still shows the free plan after a few days, try [github.com/settings/copilot](https://github.com/settings/copilot) and follow the prompts. **If you are only offered paid plans, do not buy anything.** Wait a few days and try again, and contact GitHub Support if it still doesn't work.

If your application is rejected, read the reason in the email, fix it, and apply again. The most common problems are a name that doesn't match the name BYU has for you, missing billing information, two-factor authentication turned off, an unverified BYU email, location sharing turned off, a VPN, or a blurry photo. If you are still waiting when we start using Copilot, you can use Copilot's free plan, which is limited to 2,000 code completions per month.

### 2. Tell Git who you are

Git attaches a name and email to every commit you make. Set them once on each computer by running these commands in the terminal, using your own name and the email from your GitHub account:

```
git config --global user.name "Your Name"
git config --global user.email "you@byu.edu"
git config --global init.defaultBranch main
```

The third command makes new repositories start on a branch named `main`, which is the name GitHub uses. Without it, some computers name the first branch `master`.

### 3. Sign in to GitHub from VS Code

Click the **Accounts** icon (the person at the bottom of the left sidebar) and choose **Sign in to use GitHub Copilot**. This lets VS Code push your code to GitHub and turns on Copilot.

![The VS Code Accounts menu with Sign in to use GitHub Copilot highlighted](images/vscode_accounts.png){:width="500px"}

## Agentic Coding

Colab's AI features suggest a line or a block of code at a time. An **AI coding agent** works on a whole project. You describe what you want in plain English, and the agent reads your files, writes and edits code across several files, runs your program, reads the errors, and fixes them. Your job shifts from typing every line to describing the problem clearly, reviewing what the agent wrote, and testing whether the result is right.

These are the three agents we support in this class:

**[GitHub Copilot](https://github.com/features/copilot)** is built into VS Code. Open the chat panel (the chat icon in the title bar, or **Ctrl+Alt+I** on Windows and **Ctrl+Cmd+I** on a Mac), set the mode picker at the bottom of the panel to **Interactive** (**Agent** in some versions), and describe what you want. The agent edits your files and runs commands, asking your permission as it goes. Leave it there. Copilot is free with the Student Developer Pack, and **it is all you need for this class.**

**[Claude Code](https://claude.com/product/claude-code)** from Anthropic and **[Codex](https://openai.com/codex/)** from OpenAI are agents that you can run in the VS Code terminal or in their own VS Code extensions. Claude Code requires a paid plan of about \$20 per month. BYU students get Codex at no cost through **CES ChatGPT Edu**, the university's managed ChatGPT environment (see BYU's [CES ChatGPT Edu page](https://ai.byu.edu/ces_chatgpt_edu){:target="_blank"}). Both are optional, but they are generally more capable than Copilot on larger projects, and either is worth trying for the final project.

Whichever agent you use, the results depend on how well you understand the problem. If you can describe the inputs, the steps, and the expected output clearly, an agent can build a surprising amount. If you can't, it will confidently build the wrong thing. That is why the first half of this course taught you to program by hand: you need to be able to read what the agent writes and tell whether it is correct.

---

# Pre-Class Quiz Challenge

Before class, do the following:

1. Install Python, VS Code, and Git using the [Setup Guide](#setup-guide)
2. Create your GitHub account and verify your @byu.edu email ([Step 1](#1-create-a-github-account-and-apply-for-copilot) above)
3. In the VS Code terminal, run `python --version` and `git --version` (use `python3` on a Mac)

Take **two screenshots**: one of the VS Code terminal showing the output of both commands, and one showing your verified @byu.edu email on GitHub (**Settings → Emails**). Upload both with your Pre-Class Quiz.

If something won't install, upload a screenshot of the error instead and come to class early. TAs will be available to help.

---

## Turning in/Rubric

**Rubric:**

|                      Item                      | Points Possible |
|:----------------------------------------------:|:---------------:|
| Part 1 - Reading exercise, due before class: every exercise completed or attempted | 80 |
| Part 2 - In-class quiz at the start of class | 20 |
| <div style="text-align: right">**Total**</div> |       100       |

---

The following is not a part of the rubric, but specifies how you can lose points. For example: if you fail to upload your file correctly.

| **Reasons for Points Lost** |    **Amount**     |  
|:---------------------------:|:-----------------:|
|  File uploaded incorrectly  |       -10%        | 
