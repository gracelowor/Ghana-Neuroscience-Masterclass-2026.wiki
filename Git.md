# Installation instructions
We will be using the version control tool 'git', along with the website [GitHub](http://github.com/) and/or a graphical interface [GitHub Desktop](https://desktop.github.com/).

If you don't have an account yet, please sign up at [GitHub](http://github.com/). Add your [GitHub](http://github.com/) account username to your profile on the 'People' page.

Next, make sure you have access to the 'git' software

**macOS:**

Type 'git --version' at a prompt in Terminal to see if this is already installed. You may get a message asking if you would like to install 'command line tools'. If so, click 'Install'.

If you don't already have it and you don't see the message above, you can install Git by installing Xcode through the App Store.

If neither of the previous options works for you, install 'git' by following the instructions at [Installing Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

**Windows:**

Download and install [Git for Windows](https://gitforwindows.org/). (You probably want the 64-bit version.) When prompted to select line endings, choose the option to checkout 'as is' and commit 'unix style line endings'.

**Linux:**

If this isn't already installed on your distribution, install 'git' using the instructions at [Installing Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

**All Platforms**

We will use the [GitHub Desktop](https://desktop.github.com/) interface to make Git a bit easier to use; please install it.

***

# Git Cheat Sheet
[Git Cheat Sheet](https://about.gitlab.com/images/press/git-cheat-sheet.pdf)

**Alternative Interfaces for Git**

* [GitHub Desktop](https://desktop.github.com/) (This is our recommendation for git beginners.)
* [Git for Windows](https://gitforwindows.org/) includes a GUI interface.
* [Visual Studio Code](https://code.visualstudio.com/) includes Git compatibility built-in.
* [PyCharm](https://www.jetbrains.com/pycharm/) includes Git compatibility built-in

# Basic Git Workflows

Fork the Ghana-Neuroscience-Masterclass-2026 repo
Navigate to the [Ghana-Neuroscience-Masterclass-2026](https://github.com/gracelowor/Ghana-Neuroscience-Masterclass-2026) repo (or just scroll to the top of this page) and click "Fork" at the top right (or just scroll to the top of this page).

## Single-user repository -- clone a repository
Clone from GitHub:
```
$ git clone https://github.com/username/Ghana-Neuroscience-Masterclass-2026 # clones into ./Ghana-Neuroscience-Masterclass-2026
```

### A useful trick

Install your local repo in python so that you can edit in place:
```
$ pip install -e Ghana-Neuroscience-Masterclass-2026/
```

Single-user repository -- commit a specific set of files, push to server/remote
```
$ git pull # make sure we have the latest changes from the server
$ git add some_file # stage the file we want to commit
$ git add some_other_file # stage another file
$ git commit -m "your commit message" # commit staged files
$ git push # off we go
```
Pull requests -- proposing changes to someone else's repository
navigate to the repo on Github and "open a pull request"

Syncing upstream changes
```
$ git remote add upstream https://github.com/gracelowor/Ghana-Neuroscience-Masterclass-2026
$ git pull upstream main
$ git push origin main
$ # open a PR
```

Feature branches -- keeping one set of changes isolated from another
```
$ git checkout main # just to make it clear which branch we start from
$ git checkout feature_branch
$ # ...edit...
$ git add some_file
$ git commit -m "your commit message"
$ git checkout main # change is committed, but not to main
```

Feature branches -- these can be stored remotely too, of course
```
$ git checkout main
$ git checkout feature_branch
$ # ...edit...
$ git add some_file
$ git commit -m "your commit message"
$ git push origin feature_branch
$ git checkout main
```

Feature branches -- merging your changes back in
```
$ git checkout feature_branch # make the new branch
$ # ...edit...
$ git commit -m "your commit message" # commit changes
$ git checkout main # when ready, head back to main
$ git merge feature_branch # merge feature_branch --> main.
```

Questions and Discussion:

If you have questions or need help, email Grace Lowor (gracelowor@gmail.com) or another course TA (see the [People](https://github.com/gracelowor/Ghana-Neuroscience-Masterclass-2026/wiki/People) page for contact information).