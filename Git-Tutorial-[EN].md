GIT is an advanced versioning tool and provides many advanced features to simplify version management.

*Open IoT Academy* developers are free to use all GIT features, but Open IoT Academy recommends following instructions to manage the code versioning and contribute on Open IoT Academy. It also simplifies the integration of newbies.

## 1. Get Open IoT Academy Code Base (Repository)

If you want to contribute to a project, you need to get the project repository. Open IoT Academy does not allow developers to modify the original repository. Instead, a developer shall create its own copy of the target repository using Git Fork, and shall work on the own copy. 

### 1.1. Create a Repository Fork
If you have not forked the target repository yet, just use GitHub UI to fork the target repository.

![](https://github.com/OpenIoTAcademy/Resources/blob/master/Images/GitHubFork.png)

Now, use *git clone* command to clone your repository from remote to your local.

> git clone https://github.com/<GIT_USER_NAME>/<REPO_NAME>.git

When you clone a git repository, a _local master_ branch is created and tracks _remote master_ branch.

Now, go to the directory and start to use the repository.

For the first time, you may need to set your name and e-mail for the repository which will be shown as author details. 

> git config user.email "you@example.com"

> git config user.name "Your Name"

Using the fork, we create a new copy of the target repository and it is better to need to link the target repository with our local repository. 

> git remote add upstream https://github.com/OpenIoTAcademy/<REPO_NAME>.git

### 1.2. Sync your local repository with target repository **
If you forked the target repository and cloned it before as explained in section 1.1, there is no need to do the same thing for each time. 

Just, the target repository may be modified by other developers and before any effort, the local repository must get all updates from the target repository.

We recommend checking out the local master and applying a hard reset at the beginning of the effort. 

> git checkout master

> git fetch upstream master

> git reset --hard upstream master

## 2. Working with branches**
The developer is free to use any branch during the development and can use its local master for development unless the developer does not work on two different tasks.

The important thing is that the working branch must be up-to-date with the master branch of the target repositor.

If you have just started a new task, we recommend a hard reset to master branch of the target repository.

> git fetch upstream master

> git reset --hard upstream master

Or, you could pull all changes if you don't have any unrelated commit in your local branch.

> git pull --rebase upstream master

## 3. Committing Changes

Once the modifications have done or want to save intermediate changes in the local branch, please commit the modifications. Use *git commit* command with -am parameters to commit your changes (-a: git add -m: message)

> git commit -am "T-{IssueNo} : The Commit Message"

or if you would like to commit only some of the modified files, instead of all modified files, specify to be committed files and commit using -m flag. 

> git commit {Files/Folders to commit} -m "T-{IssueNo} : The Commit Message"

**IMP - Commit Message Convention:** Commits and tickets (GitHub Issues) in the repository should be mapped to trace commits easily. So, when committing a new change, please use the following notation.

> "T-{TicketNo} : {Your Commit Message}"

Example; if the ticket name is T-56 and your commit message is “Feature XXX is implemented”, then the comment message should be like following

> git commit -am "T-56 : Feature XXX is implemented "

### 3.1 Squash Commits (Merge multiple commits into a single commit):
You may want to commit your changes for intermediate steps like step1, step2 as a backup during the development and once all effort is done, please merge all your intermediate commits into a single commit before pushing to the remote; *Open IoT Academy* especially expects a clean and straightforward git history.

Example

> git commit -am "T-999 : Initial implementation for Ticket 999"

> git commit -am "Comments are added"

> git commit -am "Unittest are implemented"

In the above case, you will have tree intermediate commits, please merge them into a single commit using *git rebase -i* (i: interactive) command.

> git rebase -i HEAD~{Num of commits to be merged}

In the above example, there are three commits so the command should be

> git rebase -i HEAD~3

When you call this command, git opens a window.

![](https://github.com/OpenIoTAcademy/Resources/blob/master/Images/GitSquash1.png)

In that window, you will see your commits. In that editor, type 'i' to switch to “edit” mode. Do not change the first item, but replace 'pick' expressions with 'squash' or ‘s’ of all other commits. See the following picture

![](https://github.com/OpenIoTAcademy/Resources/blob/master/Images/GitSquash2.png)

When you finish, press 'ESC' to enter command mode and type ':', 'w' and 'q' to save(w) your changes and quit (q). GIT rebases your changes and opens another window to modify your commit messages.

![](https://github.com/OpenIoTAcademy/Resources/blob/master/Images/GitSquash3.png)

In that window, you can change your commit messages. You can delete messages except first one, and you can write a clear explanation in the commit message.

![](https://github.com/OpenIoTAcademy/Resources/blob/master/Images/GitSquash4.png)

Once you have done your modification, you can type 'ESC', ':', 'w' and 'q' to save and exit to complete squash.

Your commits are merged into a single commit.

## 4. Push Your Local Changes to Remote

Once all modifications are done, please push local changes to remote using *git push* command, but before that, you need to be sure whether if your local branch is still up-to-date by remote. It is because while you are developing your code, other commits might be merged to master branch and new commits may conflict with yours. 

All conflict must be solved in the local before pushing the remote. 

To solve that, please fetch all commits from the remote master; just rebase your local branch with remote master.

> git pull --rebase upstream/master

In that case, you may have conflicts, so please solve conflicts first; please use "git mergetool" to resolve the conflicts). After conflicts are resolved, please push your code to remote.

> git push origin {LOCAL_BRANCH_NAME}

Example, if you are working on the master branch, use 

> git push origin master

Now, your changes are in your remote, and you can create a Pull Request in GithHub UI from your remote branch to the master branch of the target repository.

## 5. Creating a Pull Request.
Please use GITHUB UI to create a Pull Request(PR). First, open your repository in Github, and press the "New Pull Request" button. 

![](https://github.com/OpenIoTAcademy/Resources/blob/master/Images/PR1.png) 

Then, please select the branch which has your new commits, than press "Create Pull Request" button.

![](https://github.com/OpenIoTAcademy/Resources/blob/master/Images/PR3.png)

## 6. Fixing Code Review Bugs and Comments.

Open IOT Academy uses built-in Github code review tool to review code modifications in the pull request. The developer has to fix code review bugs and comments. Once the developer is fixed the issues,

- a. Commits modifications first in the local branch (Section 3)
- b. Push commits to the remote branch. 
  **[IMP]** Please do not squash commits until code review is completed. Just push new commits otherwise code review tools may not differentiate modifications in squashed commits and does not update the code review.
- c. Once fixes pushed to remote, Pull Requests will be updated automatically. If reviewers do not accept the changes or they have added new bugs/comments, the developer must repeat the steps until the review is completed accepted.

**Final**

If the repository master, accepts the changes and your changes pass all tests, the repo master merges the commit into the master branch and deletes your remote branch.

Until Code Review completed, you may need to push several commits about fixes, but buggy commits and intermediate commits to fix the issues should not appear in the stable mainline (master branch).

Herein, the repository master uses Squash option while merging the accepted pull request.
