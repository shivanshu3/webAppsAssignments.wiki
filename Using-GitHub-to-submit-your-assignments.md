This page describes how to use the GitHub command line to work on your assignments and to submit to an appropriate branch.

# 0) Installing GitBash

Windows users: if not done already, please download and install GitBash, as you will need this software to run the Git commands.`
`https://git-scm.com/downloads

MacOSX and Linux users: the procedure will be different, but once installed, the Git commands will be the same. On Linux, Git might already be installed.

*For all the following steps, you will use Git Bash, so please open it. You should see a console window.*

# 1) Setting up your name and email address

You will need to do this only once. Git will tell you upon committing if it's not already done.

Execute the two following commands. You can Copy and Paste them (to paste, right click in the console, and select Paste. Ctrl+V will not work in the console). *Replace John Doe and johndoe@example.com by your real name and email address*

```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

# 2) Cloning your GitHub repository on your computer

You mst "cloning" (copying) the contents of your GitHub.com repository on your computer. You should do this only once.

In GitBash, navigate to the folder in which you would like to import your GitHub repository (i.e., such as the Desktop folder, on Windows). As the default folder is your user profile (in Windows), to reach the Desktop, you would typically need to type `cd Desktop`.

Helpful commands:
* `cd directory`: to navigate to _directory_
* `ls`: to view the files in the current directory

Tip: you can press [Tab] to complete a directory or file name.

To perform the clone, you need to find out the URL to your repository, on `www.github.com`. Open up the page corresponding to your repository, click on the "Clone or Download" button, and copy the link. The address should start with `https://github.com...`.

To clone, type:
```
git clone url_of_your_repository
```

# 3) 