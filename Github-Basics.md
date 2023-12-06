# Github Basics
This tutorial is for students who need to modify the code base on Github, having no experience with Git before.<br>  
Git is a type of *version control system* that allows multiple collaborators to contribute to the same project. Collaborators are able to write code locally, before pushing all their code to the remote branch for others, who can pull the latest changes to their own local repository. It also allows you to save previous versions, so you can revert back to these versions if errors occur.<br>

## Repository Setup
**Step 1: Install Git on the local machine**<br>
Follow instructions at : https://git-scm.com/book/en/v2/Getting-Started-Installing-Git<br>  
**Step 2: Get the remote repository URL**<br>
To be able to make changes to the repository, you may need to ask your supervisor for an invitation to the remote repository. Then to clone the code base onto your local machine, copy the repository URL as shown in the following example<br>
![git_example](https://github.com/WEHI-ResearchComputing/bioconductor_maintenance/assets/140672028/1bb27cbd-5144-4bed-b04e-a6bb89ca169b)<br>  
**Step 3: Make a local copy of the repository**<br>
Open a command line window (E.g. Command Prompt or PowerShell on Windows)  on your local machine, change directory to where you want using
```
cd [directory name]
```
Then create the local copy, clone using
```
git clone [clone URL]
```
Everytime you want to make changes to the repository, you need to change your directory in command line to that repository, then carry out commands.

## Pulling From A Remote Repository
Before making changes to a remote repository, you may want to pull all the latest changes that have been made to the remote repository first and merge it with your local repository. This ensures you're code is up to date with everyone else.
To do this, run the command:
```
git pull origin [remote-branch-name]
```
To prevent losing uncommitted data, commit or stash your local changes to git first before pulling (Git will abort the pull if there are uncommitted changes).


## Pushing To The Remote Repository
To make changes to the remote repository, do the following
**Step 1: Using git to stage changes**<br>
After making changes to files on your local machine, open command window again to stage the changes. Change directory to where the local repository is located, to stage all the files in the repository, use command:
```
git add . 
```
To stage only specific files:
```
git add [file name] or [file path]
```
**Step 2: Commit changes to local repository**<br>
Add the files to local repository using command:
```
git commit -m "message"
```
Note: Ensure that the "message" is meaningful to describe the changes made in this commit.

You may also need to setup your identity before committing if you haven't done so already. Git requires you to associate your commits with an identifiable user. Use the following commands with your own email and name:
```
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```
Remove --global if you want to set user for this repository only.<br>
**Step 3: Push changes to remote repository**<br>
At this step, if you want to make your change visible to everyone, use the following command to push changes to the remote repository. 
``` 
git push origin [branch name]
```
After pushing changes once, git will remember your remote branch and further pushs can be made with simply
```
git push
```

## Working on a branch
Branches in Github are independent lines of development. Multiple people can concurrently work on developing different features, without getting in each other's way. In this project we use a development branch to make and test changes, before pushing them to the master branch, which is the finalized version of the package.

To check the current branch you are working on, use:
```
git status
```
![image](https://github.com/WEHI-ResearchComputing/bioconductor_maintenance/assets/80197186/14674154-6638-420c-ac66-2811d9252e61)

To start working on another branch, use:
```
git checkout [new_branch]
```

To look at all branches, use:
```
git branch -a
```



