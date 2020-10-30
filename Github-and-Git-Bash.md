Create a Github Account if you have not already: [Here](https://github.com/)
Git Bash Download - [Download Here](https://git-scm.com/download/win)

Once Git Bash is installed, the following commands will set up your Git:

* `$ git config --global user.name "Your name here"`
* `$ git config --global user.email "your_email@example.com"`
* `$ git config --global color.ui true`

# SSH Keys

## Generating SSH Keys
Generating the SSH Keys is the next step to successfully use Github. Complete the keys as prompted in the Git Bash window. **Remember**: Public keys are the keys that are public and can be shared while Private keys remain private and should never be shared. 

* `$ ssh-keygen -t rsa -C "your_email@example.com"`

Now you will need to add the Private Key: 
 1. Start the ssh-agent and you will receive a PID number if successful: 

* `$ eval $(ssh-agent -s)`

2. Add the private key command, you may need to adjust the file location and add the name of the key file. Input the passphrase as requested.

* `$ ssh-add ~/.ssh/id_rsa`

## How to Add SSH Keys
Once the key is generated you can find it within the file directory you created it on your local machine. You can now add it to Github: 

1. Sign in to your Github if you have not already.
2. Go to your **Account Settings** (upper right corner of the screen).
3. Select **SSH Keys** on the left toolbar.
4. Select **Add SSH Key** on the upper right of the screen. 
5. Label your key accordingly and paste your public key in the space below the label. 
> The public key will start with ssh or ecdsa, while the private key will start with a ------Begin Certificate---. 
6. To test if your add of the key was successful, you may run the following command in Git Bash 

* `$ ssh -T git@github.com`

7. The command should produce something like this as a response if successful. 
* `Hi username! You've successfully authenticated, but Github does not provide shell access`.

# GIT Bash Commands Cheat Sheet 

## Changing Repositories
1. Make sure the repository has been created in Github.
2. In Git Bash, view the current repository that you are in.

* `$ git remote -v`

3. Now that we know what repository we are in, we can change with the following command. You will need to modify the command with your Github URL, username, and repository name.

* `$ git remote set-url origin git@github.com:user/repositoryname.git`

4. Double check the repository has changed with the command in step 2. 

## How to Push to Github
1. Ensure you are in the correct repository.
2. Run the following commands:
 
* `git init`
* `git add .`
* `git commit`
* `git status`
* `git push https://github.com/jegraham/jegraham.github.io main`
* `git remote show https://github.com/jegraham/jegraham.github.io.git`
* ``git log``

3. You can also skip the staging section on existing files. the -m commits are reserved for small changes.
* `git commit -a -m "message"`

4. Other ways to push if the above is not working 
* `git push -u origin master`
* `git push origin main --force`

## How to change a branch 

* Create a new Branch `git branch <new branch name>`
* Create and Switch to New Branch `git checkout -b <new branch name>`
* `git checkout -b main`
* `Switched to a new branch 'main'`
* What branch are we on (green one) `git branch`



## Getting More Information about our changes 
* Logs `git logs`
* -p flag or Patch. It will show the details about each commit including the message, differences, who and when `git log -p`
* Search for a specific commit and grab the id in the logs `git show` 
* Files that were changed and where they were moved `git log --stat`
* To review differences the first has more information `git diff` or `git -u`
* This will show the changes while in the staging environment `git add -p` or `git diff --staged`

## Deleting and Renaming Files 
* To delete you need to be in the directory the file is located then run `git rm <filename>` don't forget to write the commit message
* Rename files `git mv <filename> <new_filename>`
* Tell git to ignore certain files `.gitignore`


## Undoing Changes 
* Run `git checkout <filename>` to undo changes.
* 'git status' will tell us if the changes were made.

OR 

* Run `git reset HEAD <filename>` to undo or remove objects from the staging area.


## Amending Commits (LOCAL only)
* To overwrite previous commits `git commit --amend` Double check the changes you did before this command is correct and the commit message is up to date.


## Rollbacks 
* Revert changes that were previously made `git revert HEAD`. This will show the exact changes that were made, it is best to enter a reason for the Rollback (similar to how to commit messages work). 
* It is a good idea to look at the logs to see further details on the revert and the changes that were made.

* Revert to specific commit `git revert <Commit Id as found in Logs>`








