Git is version control software for, you guessed it, software projects. It allows teams to all contribute code to the same codebase (repository) in an organized manner.

Once Git is installed on your computer, there are a number of ways to work with it:
* the terminal or command line
* a GUI (graphical user interface) aka a piece of 3rd party software

While a GUI may be helpful for large projects, the terminal can be just as useful for small chunks of code within a smaller team.

## Setting up a new project
1. Open VS Code and access the Terminal by going to the menu and selecting **Terminal > New Terminal**
2. A new project is typically _cloned_ by typing `git clone <git repo url>` into the terminal.
3. Navigate to your folder of choice using `cd <folderName>` and `ls` to see where you are in relation to the terminal.
4. Once in the folder location you want your project to live in, type `git clone https://github.com/karlnoelle/minnyscript.git` (or whatever repository URL you're working with)
5. After the clone is complete, navigate into the folder with `cd <folder name>`
6. A typical app these days has a file named **package.json** which lists out the app's dependencies. We need to install these to allow our app to run on our machines, what is referred to as "locally".
7. Type `npm install` to install all dependencies listed in the package.json.
8. Type `npm start` to start the project.

## Typical Git Workflow
1. After you've made your changes (such as [write code, change files, delete some things]), it's now time to add the files to your "staging area" (the staging area is the group of files you're preparing to commit.)
`git add .` adds all changed and deleted files to the staging area
2. Once staged, it's time to commit the files to be changed. This finalizes the change on your local computer.
`git commit -m "changed lots of stuff, deleted other stuff"` the `-m` with a message in quotes is how you append a commit message to the commit. Use commit messages to describe what changes you made so others can be informed. If you don't use `-m` git will open your text editor to enter a commit message.
3. You can create as many commits as you'd like on your computer, but no one will see them until you push your changes.
`git push` will take all of your commits and _push_ them to the remote repository (the place the codebase lives online, generally Github or some other git-supported repository website.)
4. Now pretend you're the other person waiting to receive the new code changes.
`git pull` will _pull_ down changes from the remote repository and update your local codebase with the new changes.

Use `git status` to view the status of your working tree (the changes you've made but not staged or committed.)