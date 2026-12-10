# Shortest Path, Longest Wait: start here

**WiDS 6.0** · From graph algorithms to the Travelling Salesman Problem

Imagine a delivery driver who has to visit 20 cities and return home by the shortest possible route. Checking every
route would take longer than the age of the universe. In four weeks you will build the graph toolkit behind that
problem, then solve it two ways: an exact solver, and a clever shortcut inspired by how metals cool.

This repository holds the **reading material and the weekly pages**. You do **not** put your solutions here. Your
solutions go in **your own copy of the template repository**, which you create in Step 2 below.

**Quick links**

| What | Link |
|---|---|
| Problem lists, points and leaderboard | https://wids26-splw.streamlit.app/ |
| Template repository (make your own copy) | https://github.com/KJ-ai139/WiDS-26-Shortest-Path-Longest-Wait-template/generate |
| Registration form | https://forms.gle/TzVUsxGru1UyaX5X8 |

---

## The schedule

| Week | Topic |
|---|---|
| 1 | Graph basics: representations, BFS and DFS (bonus: DSU) |
| 2 | Dijkstra's algorithm and minimum spanning trees (bonus: MST with DSU) |
| 2.5 | Buffer: catch up on backlog, P vs NP, bit operations, recursion practice (optional but recommended for beginners) |
| 3 | Held-Karp: an exact solution to the Travelling Salesman Problem |
| 4 | Simulated annealing vs. Held-Karp |

Each week has a folder in this repository with its topics, reading and problem list.

**What you need:** basic programming in any language (loops, functions, arrays), such as what CS101 covers.
It is not mandatory if you are willing to put in extra time in the first week. You will write your solutions in
**C++ or Python** (files ending in `.cpp` or `.py`).

---

## Step by step: from nothing to your first solution

### Step 1: Create a GitHub account

If you already have one, skip to Step 2. Otherwise go to https://github.com/signup, sign up and verify your email.

### Step 2: Make your own repository from the template

1. Open the template link: https://github.com/KJ-ai139/WiDS-26-Shortest-Path-Longest-Wait-template/generate
2. Under **Owner**, keep your own username.
3. Type a name for the repository, for example `wids-graphs`.
4. Choose **Public**. This is important: the check that counts your solutions cannot read private repositories.
5. Click **Create repository**.

You now have your own repository with a folder for each week (`week1`, `week2`, and so on) and a README
with the naming rules.

Check it worked: open your repository's address in a private/incognito window. If you can see it without logging in, it is public.

### Step 3: Submit the registration form

Open the form: https://forms.gle/TzVUsxGru1UyaX5X8

- Give the link to **your own repository** (it looks like `https://github.com/your-username/wids-graphs`),
  **not** the template link.
- Choose a **codename** of at least 6 characters. It lets you see which of your solutions have been recorded. Pick
  something only you know, do not use your real name, and do not reuse a password.
- You submit the form **once**. If your repository link ever changes, submit it again.

### Step 4: Pick a problem and solve it

1. Open the problem list at https://wids26-splw.streamlit.app/ and choose a problem from the current week. Each one has an ID such as `W1-05`.
2. Click **Open** to go to the problem on its website (LeetCode, CSES or Codeforces) and solve it there.
3. Submit your solution on that website until it is marked **Accepted**. Only add solutions that you wrote and got accepted.

### Step 5: Name your file after the problem ID

The ID must come **first** in the file name:

| Problem | Good file names |
|---|---|
| W1-05 | `W1-05.cpp`, `W1-05_counting_rooms.cpp`, `w1-05.py` |

- Capital letters do not matter.
- Use `.cpp` or `.py`.
- One file per problem. If you keep two versions, only one counts.
- Do not zip your files.

### Step 6: Add the file to your repository (no git needed)

**Option A: paste your code in the browser**

1. Open your repository on GitHub and click the folder for the week (for example `week1`).
2. Click **Add file**, then **Create new file**.
3. In the name box, type the file name, for example `W1-05.cpp`.
4. Paste your code into the big text area.
5. Scroll down and click **Commit changes**, then **Commit changes** again in the box that appears.

**Option B: upload the file from your computer**

1. Open your repository and click the folder for the week (for example `week1`).
2. Click **Add file**, then **Upload files**, and drag your solution in.
3. Scroll down and click **Commit changes**.

A file only counts once it is **on GitHub**. A file sitting on your laptop does not.

**If you already use git**

```
git clone https://github.com/your-username/wids-graphs.git
cd wids-graphs
# put W1-05.cpp inside the week1 folder
git add .
git commit -m "Solve W1-05"
git push
```

### Step 7: Check that it was counted

The mentors run the check on everyone's repositories every so often, so a new solution can take a day or so to appear.

1. Open https://wids26-splw.streamlit.app/
2. Type your **codename** in the box at the top.
3. In the Problems tab, solved problems show **Solved**, with the file that was found. Problems that were not found
   show the file name the checker is looking for.

### Step 8: Keep going

Repeat Steps 4 to 7. Your points and your place on the leaderboard update as your solutions are found.

---

## Something not showing up?

| What you see | What to check |
|---|---|
| "No match" when you enter your codename | Type it exactly as in the form (capitals do not matter). If you submitted the form more than once, only the latest codename works. If two people picked the same codename, neither works, so resubmit with another. |
| A solution still says "Not found yet" | Wait a day after adding it. Then check that the file is on GitHub, that its name **starts with the problem ID** and ends in `.cpp` or `.py`, and that you did not save it on another branch. |
| The checker cannot read your repository | Make sure it is **Public** (Settings, then Danger Zone, then Change visibility). Also check that you submitted your own repository's link, not the template's. |
| You changed your repository name or moved to a new repository | Submit the form again with the new link. |
| You do not see your name on the leaderboard | You appear once the mentors' check has found at least one solution. |

Still stuck? Ask in the WhatsApp group and share what you tried.

---

## Points and the leaderboard

- Only problems from the official lists count, and each counts once.
- Points follow the difficulty tier: Easy 1, Medium 2, Hard 3. Deliverables, such as a solver, are marked on their rows.
- Each week mixes mandatory problems and optional ones. The optional ones are there if you want to compete for the special treat.
- Ties go to whoever reached their score first.

## Your own work

Write your own solutions. Discussing ideas with others is welcome, but copying code or pasting AI-generated solutions
defeats the point of the project. The mentors may review any file you submit and ask you to explain it. Solutions that
turn out not to be your own will not count, and the certificate may be withheld.

## Mentors

Kaushik Jibhkate and Dhruv Parsewar · WiDS 6.0
