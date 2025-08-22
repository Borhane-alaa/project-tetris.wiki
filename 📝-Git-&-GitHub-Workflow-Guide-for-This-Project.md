<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📝 Git &amp; GitHub Workflow Guide for This Project</h1>
<p>This guide explains <strong>how to manage version control</strong> for this project using Git and GitHub. Follow it step by step to keep your code organized, safe, and up to date.</p>
<hr>
<h2>1️⃣ Initial Setup (One-Time)</h2>
<h3>1.1 Install Git</h3>
<ul>
<li>
<p><strong>Windows:</strong> <a href="https://git-scm.com/download/win">Download Git</a></p>
</li>
<li>
<p><strong>macOS:</strong> <code inline="">brew install git</code> or <a href="https://git-scm.com/download/mac">Download Git</a></p>
</li>
<li>
<p><strong>Linux:</strong> <code inline="">sudo apt install git</code> (Debian/Ubuntu) or <code inline="">sudo dnf install git</code> (Fedora)</p>
</li>
</ul>
<p>Check installation:</p>
<pre><code class="language-bash">git --version
</code></pre>
<hr>
<h3>1.2 Configure Git Identity</h3>
<p>Set your GitHub username and <strong>noreply email</strong> (to protect your privacy):</p>
<pre><code class="language-bash">git config --global user.name "Borhane-alaa"
git config --global user.email "228096613+Borhane-alaa@users.noreply.github.com"
</code></pre>
<p>Verify:</p>
<pre><code class="language-bash">git config --global --list
</code></pre>
<hr>
<h3>1.3 Connect Local Repository to GitHub</h3>
<p>If the repo already exists on GitHub:</p>
<pre><code class="language-bash">git remote add origin https://github.com/Borhane-alaa/project-tetris.git
git branch -M main
git push -u origin main
</code></pre>
<p>If starting a new local repo:</p>
<pre><code class="language-bash">git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/Borhane-alaa/project-tetris.git
git branch -M main
git push -u origin main
</code></pre>
<hr>
<h2>2️⃣ Regular Workflow (For Future Updates)</h2>
<h3>2.1 Check Status</h3>
<p>See which files have changed:</p>
<pre><code class="language-bash">git status
</code></pre>
<hr>
<h3>2.2 Stage Changes</h3>
<p>Add all files:</p>
<pre><code class="language-bash">git add .
</code></pre>
<p>Or stage specific files:</p>
<pre><code class="language-bash">git add path/to/file
</code></pre>
<hr>
<h3>2.3 Commit Changes</h3>
<p>Save your changes locally with a clear message:</p>
<pre><code class="language-bash">git commit -m "Describe your changes here"
</code></pre>
<hr>
<h3>2.4 Push to GitHub</h3>
<p>Send your local commits to GitHub:</p>
<pre><code class="language-bash">git push
</code></pre>
<hr>
<h3>2.5 Pull Updates (if working with others)</h3>
<p>Make sure your local repo is up-to-date:</p>
<pre><code class="language-bash">git pull origin main
</code></pre>
<hr>
<h2>3️⃣ Ignore Unnecessary Files</h2>
<p>Create a <code inline="">.gitignore</code> file in your project root to avoid committing temporary or system files:</p>
<pre><code class="language-text"># Python
__pycache__/
*.pyc
*.pyo
.env

# OS-specific
.DS_Store
Thumbs.db
</code></pre>
<hr>
<h2>4️⃣ Amending Commits</h2>
<p>If your commit has the wrong author/email or message:</p>
<pre><code class="language-bash">git commit --amend --author="Borhane-alaa &lt;228096613+Borhane-alaa@users.noreply.github.com&gt;" --no-edit
</code></pre>
<p>Force push if the commit was already pushed:</p>
<pre><code class="language-bash">git push --force
</code></pre>
<hr>
<h2>5️⃣ Quick Reference Commands</h2>

Action | Command
-- | --
Initialize repo | git init
Add files | git add .
Commit changes | git commit -m "message"
Set remote | git remote add origin URL
Push changes | git push -u origin main
Pull updates | git pull origin main
Amend last commit | git commit --amend --author="Name <email>" --no-edit
Force push | git push --force


<hr>
<h2>💡 Tips</h2>
<ul>
<li>
<p>Always check <code inline="">git status</code> before committing.</p>
</li>
<li>
<p>Use descriptive commit messages.</p>
</li>
<li>
<p>Stage only the files you want to commit.</p>
</li>
<li>
<p>Keep your <code inline="">.gitignore</code> up-to-date.</p>
</li>
<li>
<p>Use the <strong>noreply email</strong> to avoid GitHub privacy errors.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html># 📝 Git & GitHub Workflow Guide for This Project

This guide explains **how to manage version control** for this project using Git and GitHub. Follow it step by step to keep your code organized, safe, and up to date.

---

## 1️⃣ Initial Setup (One-Time)

### 1.1 Install Git

* **Windows:** [[Download Git](https://git-scm.com/download/win)](https://git-scm.com/download/win)
* **macOS:** `brew install git` or [[Download Git](https://git-scm.com/download/mac)](https://git-scm.com/download/mac)
* **Linux:** `sudo apt install git` (Debian/Ubuntu) or `sudo dnf install git` (Fedora)

Check installation:

```bash
git --version
```

---

### 1.2 Configure Git Identity

Set your GitHub username and **noreply email** (to protect your privacy):

```bash
git config --global user.name "Borhane-alaa"
git config --global user.email "228096613+Borhane-alaa@users.noreply.github.com"
```

Verify:

```bash
git config --global --list
```

---

### 1.3 Connect Local Repository to GitHub

If the repo already exists on GitHub:

```bash
git remote add origin https://github.com/Borhane-alaa/project-tetris.git
git branch -M main
git push -u origin main
```

If starting a new local repo:

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/Borhane-alaa/project-tetris.git
git branch -M main
git push -u origin main
```

---

## 2️⃣ Regular Workflow (For Future Updates)

### 2.1 Check Status

See which files have changed:

```bash
git status
```

---

### 2.2 Stage Changes

Add all files:

```bash
git add .
```

Or stage specific files:

```bash
git add path/to/file
```

---

### 2.3 Commit Changes

Save your changes locally with a clear message:

```bash
git commit -m "Describe your changes here"
```

---

### 2.4 Push to GitHub

Send your local commits to GitHub:

```bash
git push
```

---

### 2.5 Pull Updates (if working with others)

Make sure your local repo is up-to-date:

```bash
git pull origin main
```

---

## 3️⃣ Ignore Unnecessary Files

Create a `.gitignore` file in your project root to avoid committing temporary or system files:

```text
# Python
__pycache__/
*.pyc
*.pyo
.env

# OS-specific
.DS_Store
Thumbs.db
```

---

## 4️⃣ Amending Commits

If your commit has the wrong author/email or message:

```bash
git commit --amend --author="Borhane-alaa <228096613+Borhane-alaa@users.noreply.github.com>" --no-edit
```

Force push if the commit was already pushed:

```bash
git push --force
```

---

## 5️⃣ Quick Reference Commands

| Action            | Command                                                |
| ----------------- | ------------------------------------------------------ |
| Initialize repo   | `git init`                                             |
| Add files         | `git add .`                                            |
| Commit changes    | `git commit -m "message"`                              |
| Set remote        | `git remote add origin URL`                            |
| Push changes      | `git push -u origin main`                              |
| Pull updates      | `git pull origin main`                                 |
| Amend last commit | `git commit --amend --author="Name <email>" --no-edit` |
| Force push        | `git push --force`                                     |

---

## 💡 Tips

* Always check `git status` before committing.
* Use descriptive commit messages.
* Stage only the files you want to commit.
* Keep your `.gitignore` up-to-date.
* Use the **noreply email** to avoid GitHub privacy errors.