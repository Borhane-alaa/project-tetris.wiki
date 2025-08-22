This guide explains how to create and manage branches for this project using Git and GitHub. Branches allow you to work on features, fixes, or experiments independently from the `main` branch.

---

## 1️⃣ Creating a Branch

### Step 1: Decide on a Branch Name

Choose a descriptive name for your branch. Example:

```
localborhane
```

### Step 2: Create and Switch to the Branch

```powershell
git checkout -b localborhane
```

* `checkout -b` creates the branch and switches to it immediately.

### Step 3: Verify Current Branch

```powershell
git branch
```

* The active branch will have an asterisk `*` next to it.

---

## 2️⃣ Making Changes on the Branch

1. Edit, add, or delete files as needed.
2. Stage changes:

```powershell
git add .
```

3. Commit changes with a descriptive message:

```powershell
git commit -m "Add feature for localborhane branch"
```

---

## 3️⃣ Pushing the Branch to GitHub

Push the branch to GitHub and set it to track the remote branch:

```powershell
git push -u origin localborhane
```

* Future pushes can be done simply with:

```powershell
git push
```

---

## 4️⃣ Working Workflow Tips

* **Switching Branches:**

```powershell
git checkout main
git checkout localborhane
```

* **Pulling Updates from Remote Branch:**

```powershell
git pull
```

* **Merging Branch into Main:**
  After finishing work, switch to main and merge:

```powershell
git checkout main
git merge localborhane
```

* **Deleting a Branch (after merge):**

```powershell
git branch -d localborhane        # Delete locally
 git push origin --delete localborhane  # Delete on GitHub
```

---

## 5️⃣ Best Practices

* Give branches **descriptive names** (e.g., `feature-login`, `fix-bug-42`).
* Commit frequently with **clear messages**.
* Keep your branch **up-to-date** with `main`:

```powershell
git fetch origin
git merge origin/main
```

* Only merge into `main` when the branch is **tested and stable**.

---

This guide ensures that **feature branches** like `localborhane` are managed safely and efficiently, allowing collaborative work without affecting the main codebase.
