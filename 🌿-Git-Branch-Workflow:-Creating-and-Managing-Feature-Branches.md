This guide explains how to create and manage branches for this project using Git and GitHub. Branches allow you to work on features, fixes, or experiments independently from the main branch.

1️⃣ Creating a Branch
Step 1: Decide on a Branch Name

Choose a descriptive name for your branch. Example:

localborhane
Step 2: Create and Switch to the Branch
git checkout -b localborhane

checkout -b creates the branch and switches to it immediately.

Step 3: Verify Current Branch
git branch

The active branch will have an asterisk * next to it.

2️⃣ Making Changes on the Branch

Edit, add, or delete files as needed.

Stage changes:

git add .

Commit changes with a descriptive message:

git commit -m "Add feature for localborhane branch"
3️⃣ Pushing the Branch to GitHub

Push the branch to GitHub and set it to track the remote branch:

git push -u origin localborhane

Future pushes can be done simply with:

git push
4️⃣ Working Workflow Tips

Switching Branches:

git checkout main
git checkout localborhane

Pulling Updates from Remote Branch:

git pull

Merging Branch into Main: After finishing work, switch to main and merge:

git checkout main
git merge localborhane

Deleting a Branch (after merge):

git branch -d localborhane        # Delete locally
 git push origin --delete localborhane  # Delete on GitHub
5️⃣ Best Practices

Give branches descriptive names (e.g., feature-login, fix-bug-42).

Commit frequently with clear messages.

Keep your branch up-to-date with main:

git fetch origin
git merge origin/main

Only merge into main when the branch is tested and stable.

This guide ensures that feature branches like localborhane are managed safely and efficiently, allowing collaborative work without affecting the main codebase.