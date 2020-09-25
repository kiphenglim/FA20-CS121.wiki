# Quick Links

+ [Git Best Practices](#Git-Best-Practices)
+ [Git Configurations](#Git-Configurations)
+ [Working Tree Information](#Working-Tree-Information)
  + [Git Log](#Git-Log)
  + [Git Diff](#Git-Diff)
+ [Branching](#Branching)
  + [Deleting Branches](#Deleting-Branches)
+ [Git Add and Remove Files](#Git-Add-and-Remove-Files)
+ [Committing Changes](#Commiting-Changes)
  + [Squashing Commits](#Squashing-Commits)
+ [Merging Branches](#Merging-Branches)
  + [Git Merge](#Git-Merge)
  + [Git Rebase](#Git-Rebase)
  + [Merge Conflicts](#Merging-Conflicts)
+ [Undoing Mistakes](#Undoing-Mistakes)

# Git Best Practices

+ A concise summary of best practices: https://sethrobertson.github.io/GitBestPractices/

  + This is possibly the most important resource on this list + anybody can do simple Git commands, but a true developer follows all of these practices.

+ Git flow: https://nvie.com/posts/a-successful-git-branching-model/

  + Git flow is a popular Git workflow and the model we are using for this project.

+ The Git Parable: https://tom.preston-werner.com/2009/05/19/the-git-parable.html
  + This short narrative illustrates some of Git's design choices.

# Git Configurations

When your repository is first cloned, Git has no idea who you are, which is necessary for logging and blaming to work correctly. You should also configure whitespace and set up your commit template. To do all of these things, type:

```
git config --global user.name <name>
git config --global user.email <email>
git config core.whitespace trailing-space,space-before-tab,tab-in-indent
git config commit.template .gitmessage
```

A couple of things to note:

+ In the username configuration, your full name should be in quotation marks since there is a space in it.
+ In the whitespace configuration, do not add a space after the commas

You can check whether the settings have updated with the correct values using

```
git config -l
```

# Working Tree Information

## Git Log

It is often useful to see an overview of the changes that have been made between versions. The tool for this job is ```git log```, which tells you the order of commits.

+ To view a branch's history, type:

  ```
  git log
  ```

  This will give you the revisions made in your current branch. Each commit is composed of a unique commit hash, an author, a timestamp, and a commit message.

+ To view all branches' histories, type:

  ```
  git log --all
  ```

  This will give you revisions made across all the branches.

+ To view a visual representation of all branches' summarised histories in chronological order, type:

  ```
  git log --decorate --graph --all --oneline
  ```

  This will give you an entire tree, showing individual commits and relationships between the branches. If you would like a chronological display, you can add `--date-order` to the end of the previous command.

## Git Diff

Sometimes you want to see which lines have been changed within the files. The logs do not give you this low-level information, but ```git diff``` does! Note that this command relies on knowing the commit hashes + even the short hashes are difficult to remember! It may be useful to have another window open so that you can easily reference the logs.

+ To see differences between the `HEAD` (i.e. your current working tree) and a previous commit, type:

  ```
  git diff <commit>
  ```

+ To see differences between two commits, type:

  ```
  git diff <commit1> <commit2>
  ```

# Branching

Git is extremely friendly to branching! There are several different repository workflows, but one of the most common is the Git Flow, which is what we are using. In essence, there are always two branches with an infinite lifetime: master and development. The master branch contains production code: everything in master should be working and deployable. The development branch contains ready changes for the next release.

When you begin to tackle a ticket, you want to create a new branch off of development with a descriptive name. Your branch names should be short but let others know what the purpose of the branch is. Stick to the imperative mood + the branch name should finish the sentence "This branch will..." and not sound weird.

For instance, if you are going to update the license text, your new branch can be called `update-license-text`. Or if you are removing the notification table on the database, your new branch can be called `remove-notification-table`.

To make a new branch, type:

```
# Make sure you are on branch you want to fork from

git checkout <base-branch>
git checkout -b <new-branch-name>
```

Then if you type `git branch`, you should see a list of all the branches on your local machine and an asterisk next to the active branch.

Every single new feature you are working on should have a separate branch.

## Deleting Branches

The goal of every branch (other than `development` and `master`) is to be merged in at some point. Otherwise having many branches means that there are many different versions of the code base but we want all of the working features to live in one place without there being excessive redundancy.

At some point, a branch is going to become obsolete. This might be because you have decided that a feature is not worth working on or if a branch has been merged in and there isn't the need to keep it around anymore.

In the case of a merged branch, you should keep the branch until the development branch has experienced another push and there are more commits in front of where the old branch is. If it is a dangling branch that you know for sure you want to throw out, you do not have to worry as much. Then, you can type:

```
git branch -d <branch>
```

and the branch alias will no longer appear when you type `git branch` or in the logs. The commits made on the branch should still be in the logs, just without the name alias.

# Git Add and Remove Files

Git does not instantaneously update the repository with the files you are adding or removing. With each addition or removal, you should alert Git of the change.

+ To add or modify files, type:

```
git add <filepath>
```

+ To remove files, type:

```
git rm <filepath>
```

+ To remove a file from the repository but keep it in the filesystem, type:

```
git rm --cached <filepath>
```

In all of these cases, you are required to commit the change for it to take effect on the Git repository. Note that `<filepath>` can be multiple space-separated file paths.

# Committing Changes

Before committing, run `git status`. This will show you which files have been modified.

+ To stage changes, type:

  ```
  git add <filepath>
  ```

This will not add ignored files. You can add as many or as few files as you would like. Paths to different files should be space-separated as usual.

+ To commit a change to git, use the command:

  ```
  git commit
  ```

  This command will open a blank file with the following message:

  ```
  Summary line (imperative mood, < 50 characters)

  A detailed description of the change (< 72 characters)

  # Remember to update the ticket with the commit ID

  ```

  You should replace each line of this commit message with something descriptive for every substantial commit. Intermediate commits, such as works in progress that you want to save before switching to another branch, can have a less detailed message but it should still indicate what the changes were so that you can squash them properly later.

+ If you are making a small change that only needs a summary line, you can type:

  ```
  git commit -m <message>
  ```

  Your message should be enclosed in quotation marks and should be fewer than 50 characters wide. But this method prevents the editor from appearing, which is nice if you are doing an interim commit, for example.

## Squashing Commits

Generally, you want to clean up your commit history before merging into another branch. Doing everything inside your local branch is always ideal because after things have been merged and pushed it becomes part of public history, which you never want to change unless you know exactly what you are doing.

Since you need to commit changes before switching branches, you may end up with many interim commits. To combine several commits into one, type:

```
git rebase --interactive HEAD~<num-commits>
```

where `<num-commits>` gives you the last N commits, or if you want up to a particular commit, give the hash:

```
git rebase --interactive <after-this-commit>
```

This will give a list of all of the commits in an editor. It would look something like:

```
pick 60042c8 Add nav to application
pick 83c9bbb Add list items to nav
pick 14a64ff Add background colour to nav and body
pick c289adc Create div for user data
pick 97178bd User data display WIP
pick 76e5811 Add padding to nav list items
pick a135e04 Implement search input for user display
pick 1bd999c Styling user data WIP. Add margin
pick 44d2565 Create nav border

# Rebase c0fa78d..44d2565 onto c0fa78d (9 command(s))

```

There are a couple of things you should keep in mind:

+ The oldest commit is listed first and the newest commit is listed last.
+ Lines can be re-ordered and are executed from top to bottom.
+ Removing any line is equivalent to discarding a commit.
+ Clearing the file will cause the rebase to abort.

Here are all of the commands that you can use:

+ p, pick
  + Use commit. The commit is left unchanged and will show up in the log the way it did before.
+ r, reword
  + Use commit but edit the commit message. The commit is left unchanged but will show up in the log with a different commit message.
  + Once you close this editor window, Git will pop up with new editor windows for each of the commits you want to reword.
+ e, edit
  + Use commit but stop for amending.
+ s, squash
  + Use commit but meld into the previous commit. The changes for this commit are combined with the previous commit.
  + Once you close this editor window, Git will pop up with a new editor window for all of the combined commits allowing you to combine the commit messages as well.
+ f, fixup
  + Like "squash", but discard this commit's log message.
  + There will not be an editor window because this log message is thrown away. Useful for when you have already written a killer message and do not need to change it.
+ x, exec
  + Run command (the rest of the line) using Shell.
+ d, drop
  + Remove commit.

Of the commands, the most frequently used are pick, reword, and fixup/squash.

Only do this on commits that have not been pushed an external repository. If others have based work off of the commits that you are going to delete, plenty of conflicts can occur. In general, do not rewrite your history if it has already been shared with others.

# Merging Branches

Once the team has decided that functionality works and is ready to deploy, we usually merge the local branch into development for review. There are two ways to do this.

## Git Merge

The classic way of merging a local branch into an existing branch is using `git merge`.

To merge another branch into the current branch, type:
```
git merge <other-branch>
```

For example, assume the following history exists and the current branch is `development`:

```
	  A---B---C new-feature
	 /
    D---E---F---G development
```

Then `git merge new-feature` will replay the changes made on the topic branch since it diverged from `development` (i.e., E) until its current commit (C) on top of development, and record the result in a new commit along with the names of the two parent commits and a log message from the user describing the changes.

```
	  A---B---C new-feature
	 /         \
    D---E---F---G---H development
```

## Git Rebase

For a cleaner commit history, many developers opt to use `git rebase`, which saves each change that has been made on a branch and replays it on another branch. Type:

```
git checkout <local-branch>
git rebase <newbase>
```

For example, assume the following history exists and the current branch is `new-feature`:

```
          A---B---C new-feature
         /
    D---E---F---G development
```

Then either
```
git rebase development
```

or

```
git rebase development new-feature
```

would both result in:

```
                  A'--B'--C' new-feature
                 /
    D---E---F---G development
```

The second command is short-hand of `git checkout new-feature` followed by `git rebase development`. When `git rebase` exits, `new-feature` will remain the checked-out branch.

Note that `development` is still behind. To fix this, type:

```
git checkout development
git merge new-feature
```

and the branch should be fast-forwarded. A fast-forward merge is important to look for because it means that you have properly done the rebase. By the end, your log should look something like this:

```
                  A'--B'--C' new-feature, development
                 /
    D---E---F---G
```

Do not rebase commits that exist outside your repository and that people have based work on. You can find an in-depth example of why can create a problem at https://git-scm.com/book/en/v2/Git-Branching-Rebasing.

##Merge Conflicts

No matter which way you chose (`git merge` or `git rebase`), you might end up with merge conflicts if you and another person have modified the same lines. In that case, you will need to manually resolve those conflicts. Git will let you know that the merge or rebase has been aborted.

To see which files you need to resolve conflicts in, type:

```
git status
```

There will be a special section that contains the merge conflicts.

Open each file in your editor. Each conflict will appear as below:

```
Here is some content in your file.

<<<<<<< HEAD
This is where your new content appears.
=======
These are the lines that your changes conflict with.
>>>>>>> new_branch_to_merge_later

Here is more content in your file.
```

Simply remove all the lines except the changes you would want to make. If you wanted to keep your changes, for instance, the file would then look like:

```
Here is some content in your file.

This is where your new content appears.

Here is more content in your file.
```

Do this for each file that has a conflict. Then add each of the files.

Once you are done,

+ If you were performing a merge, type

```
git merge <branch>
```

+ If you were performing a rebase, type:

```
git rebase --continue
```

+ If you want to stop the merge, type:

```
git merge --abort
```

+ If you want to stop the rebase, type:

```
git rebase --abort
```

# Undoing Mistakes

+ You have staged a file change but have not committed it yet. Type:

```
git restore <filepath>
```

+ You have committed a file change but have not pushed it yet. Type:

```
git rebase -i HEAD~{num-commits}
```

and either edit the commit or drop it.

If you want to edit the commit, then rebase will pause right after that commit. That is, checking the log will show that you are at a place right after the faulty commit. Make the changes you want, then to put those changes in the previous commit, type:

```
git add -A
git commit --amend
git rebase --continue
```

+ You have committed a file change and it has already been pushed.
  At this point, you would be rewriting public history, which is a Bad Practice. Fixes should come in the form of another commit.
