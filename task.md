# Task 1 — git pull

## What This Task Is About

When you are working with other people on the same GitHub repository,
someone else can push changes while you are still working.

When that happens and you try to push your own work, Git will refuse
and give you this error:

```
error: failed to push some refs
hint: Updates were rejected because the remote contains work
hint: that you do not have locally.
```

This task shows you exactly how that happens and how to fix it.

---

## Your Task

### Step 1 — Open greeting.py

Open `task1_pull/greeting.py` on your laptop.

Add your name to the print statement at the bottom so it says your actual name instead of "Student":

```python
print(greet("Your Name Here"))
print(farewell("Your Name Here"))
```

Save the file.

---

### Step 2 — Stage and commit your change

```bash
git add task1_pull/greeting.py
git commit -m "task1: Update greeting with my name"
```

---

### Step 3 — Try to push

```bash
git push
```

make a change to `greeting.py` directly on GitHub.
Your push will be rejected with an error message.

Read the error carefully. Git is telling you that GitHub has a commit your laptop does not have yet.

---

### Step 4 — Fix it

Pull the latest changes from GitHub first:

```bash
git pull
```

Now push:

```bash
git push
```

---

### Step 5 — Confirm it worked

```bash
git log --oneline
```

You should see both the instructor's commit and your commit in the history.

---

## What Just Happened

GitHub rejected your push because it had a newer commit than your laptop.

`git pull` downloaded that commit and merged it with yours.

After pulling, your laptop had both commits and was allowed to push.

**The habit to build:** Always run `git pull` before you start working. Every single time. It saves you from this situation.
