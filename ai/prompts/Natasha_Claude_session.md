I used the free version of Claude

Used the free version of Claude to create a Branch
Explain in as few steps as possible how to create a branch in Github

On GitHub.com:

Open your repository, click the branch dropdown (shows "main"), type a new branch name, and click Create branch.

From the command line:

Run git checkout -b my-new-branch (or git switch -c my-new-branch), then git push -u origin my-new-branch to publish it to GitHub.

How do I create my own branch off of the main branch

Make sure you're starting from an up-to-date main, then branch off it:

bash
git checkout main
git pull
git checkout -b my-branch
git push -u origin my-branch

(git switch main and git switch -c my-branch work too.)

On GitHub.com: open the branch dropdown, make sure main is selected, type your new branch name, and click Create branch. The new branch is created from whichever branch you had selected.
