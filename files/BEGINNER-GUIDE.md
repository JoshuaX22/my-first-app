# Your First App: TaskFlow
## A Complete Beginner's Guide to Building and Publishing

---

## What You're Building

**TaskFlow** — a personal task tracker that lets you add tasks, set priorities, mark them done, filter them, and delete them. It saves your tasks even when you close the browser.

## Skills This Project Teaches You

Every feature in this app maps to a real skill you'll reuse in bigger projects:

| What You'll Practice | Why It Matters |
|---|---|
| **HTML structure** | Every website and app is built on HTML |
| **CSS variables & responsive design** | Makes apps look good on any screen size |
| **JavaScript functions** | The logic behind every interactive app |
| **State management** | How apps track and update data (React, Vue, etc. all do this) |
| **localStorage** | Saving data in the browser (a stepping stone to databases) |
| **Array methods** (filter, map, find) | Used constantly in every JS framework |
| **Event handling** | Making buttons, inputs, and keyboards actually do things |
| **XSS protection** | A real security concept used in production apps |
| **UI/UX patterns** | Empty states, filters, animations — what real apps need |

---

## PHASE 1: Set Up Your Computer

### Step 1 — Install Claude Code

Open your **terminal** (the text-based command window on your computer):
- **Mac**: Open the app called "Terminal" (search for it in Spotlight)
- **Windows**: Open "Terminal" from the Start menu (right-click → Run as administrator)

Then paste this command and press Enter:

**Mac/Linux:**
```
curl -fsSL https://claude.ai/install.sh | sh
```

**Windows PowerShell:**
```
irm https://claude.ai/install.ps1 | iex
```

> **Jargon Buster:**
> - "Terminal" = a text window where you type commands instead of clicking buttons
> - "curl" = a tool that downloads things from the internet via the terminal
> - "sh" = tells your computer to run the downloaded file as a script (a set of instructions)

### Step 2 — Verify It Worked

Type this and press Enter:
```
claude --version
```
You should see a version number. If you get an error, close and reopen your terminal and try again.

### Step 3 — Log In

```
claude
```
This opens Claude Code. It will ask you to log in with your Claude account (you need a Pro plan at minimum, $20/month). Follow the prompts — it will open your browser to authenticate.

---

## PHASE 2: Create Your Project

### Step 4 — Make a Project Folder

```
mkdir my-first-app
cd my-first-app
```

> **Jargon Buster:**
> - "mkdir" = "make directory" — creates a new folder
> - "cd" = "change directory" — moves you into that folder
> - "Directory" = just a fancy word for "folder"

### Step 5 — Download the Starter Code

Take the **index.html** file I gave you and put it inside your `my-first-app` folder.

You can do this by:
1. Downloading it from this chat (tap the file above)
2. Dragging it into the `my-first-app` folder on your computer

### Step 6 — Open It and See It Work

**Double-click the index.html file** in your file explorer. It opens in your browser. That's it — you have a working app! Try adding some tasks.

---

## PHASE 3: Understand the Code (With Claude Code)

This is where the real learning happens. Start Claude Code inside your project:

```
cd my-first-app
claude
```

Now ask Claude Code to teach you. Try these prompts:

```
Explain the structure of index.html to me like I'm a beginner. 
What does each section do?
```

```
Walk me through what happens step-by-step when a user clicks the Add button.
```

```
What is localStorage and why does this app use it?
```

```
Explain what the renderTasks function does and why it's important.
```

> **Key concept:** Reading and understanding existing code is MORE important than writing new code. Developers spend 80% of their time reading code and 20% writing it.

---

## PHASE 4: Modify the App (Practice Coding)

Now use Claude Code to make changes. Start simple, then get bolder:

### Easy Changes (Try First)
```
Change the app name from "TaskFlow" to "MyTasks" and change the accent color to blue.
```

```
Add a character counter next to the input that shows how many characters are left out of 120.
```

### Medium Changes (Try Next)
```
Add a "due date" field so each task can have an optional deadline.
```

```
Add the ability to edit a task's text by clicking on it.
```

### Harder Changes (When You're Ready)
```
Add categories/tags to tasks, like "Work", "Personal", "Health", and let me filter by category.
```

```
Add drag-and-drop to reorder tasks.
```

> **Pro tip:** After each change, use `/plan` mode first:
> ```
> /plan Add a due date field to each task
> ```
> Claude will explain its plan before touching any code. You learn AND you stay in control.

---

## PHASE 5: Publish Your App (So Anyone Can Use It)

This is the part everyone wants to know. Here's the simplest path:

### Option A: Deploy to Vercel (Recommended for Beginners)

**What is Vercel?** A free service that takes your code and puts it on the internet with a real URL anyone can visit. Think of it as web hosting that "just works."

#### Step 1 — Create a GitHub Account
Go to [github.com](https://github.com) and sign up (free).

> **Jargon Buster:** GitHub is like Google Drive, but specifically for code. It stores your project files online and tracks every change you make. Developers call this "version control."

#### Step 2 — Install Git
Git is the tool that connects your computer to GitHub.

**Mac:**
```
xcode-select --install
```

**Windows:**
Download from [git-scm.com](https://git-scm.com/download/win) and install it.

#### Step 3 — Push Your Code to GitHub (Using Claude Code)

Open Claude Code in your project folder and say:

```
Help me set up Git for this project, create a GitHub repository called "my-first-app", and push my code to it. Walk me through each step.
```

Claude Code will handle the Git commands for you. You'll need to authenticate with GitHub when prompted.

> **Jargon Buster:**
> - "Repository" (or "repo") = a project folder stored on GitHub
> - "Push" = upload your code from your computer to GitHub
> - "Commit" = saving a snapshot of your code with a note about what changed

#### Step 4 — Connect to Vercel

1. Go to [vercel.com](https://vercel.com) and sign up using your GitHub account
2. Click "Add New" → "Project"
3. It will show your GitHub repos — select "my-first-app"
4. Click "Deploy"
5. Wait about 30 seconds

**You now have a live URL like `my-first-app.vercel.app` that anyone on Earth can visit.**

#### Step 5 — Update Your App Anytime

Every time you make changes and push to GitHub, Vercel automatically updates your live site. The workflow becomes:

1. Make changes with Claude Code
2. Tell Claude: `Commit and push my changes to GitHub`
3. Vercel detects the change and redeploys (takes ~30 seconds)

---

### Option B: Deploy to Railway (For When You Add a Backend Later)

Vercel is perfect for "frontend-only" apps (what you have now). When you eventually build apps with a server/database (called "full-stack"), Railway is better.

For now, stick with Vercel. When you're ready for backend stuff, tell Claude Code:

```
Help me deploy this app to Railway and walk me through the setup.
```

---

## PHASE 6: Level Up — What to Build Next

Now that you've built, modified, and deployed your first app, here's a progression path:

### Project 2: Personal Weather Dashboard
- **New skills:** Fetching data from an API (getting live weather data from the internet), displaying dynamic data
- Ask Claude Code: `Help me build a weather app that uses the OpenWeatherMap API`

### Project 3: Expense Tracker with Charts
- **New skills:** Data visualization, more complex state, calculations
- Ask Claude Code: `Help me build an expense tracker that shows a pie chart of spending categories`

### Project 4: Full-Stack Notes App
- **New skills:** Backend server (Node.js), database (storing data permanently on a server instead of just in the browser), user accounts
- Ask Claude Code: `Help me build a notes app with a Node.js backend and a database`

### Project 5: SaaS App (Software People Pay For)
- **New skills:** Authentication (login systems), payments (Stripe), deployment at scale
- Ask Claude Code: `Help me build a SaaS app for [your idea] with user auth and Stripe payments`

---

## Quick Reference: Claude Code Commands You'll Use Daily

| Command | What It Does |
|---|---|
| `claude` | Start Claude Code in current folder |
| `/plan` | Ask Claude to plan before coding |
| `/help` | Show all available commands |
| `/clear` | Reset the conversation (frees up memory) |
| `/compact` | Compress the conversation to save space |
| `/init` | Generate a CLAUDE.md file for your project |
| `/model` | Switch between AI models |

---

## Troubleshooting Common Issues

**"command not found: claude"**
→ Close and reopen your terminal. If still broken, reinstall Claude Code.

**App looks broken on my phone**
→ The code I gave you is already responsive (works on all screens). If your modifications broke it, tell Claude Code: `The app looks broken on mobile. Fix the responsive design.`

**Tasks disappeared**
→ localStorage is per-browser. If you switch browsers or clear browser data, saved tasks are gone. This is normal — it's why real apps use databases (your future projects will).

**Vercel deploy failed**
→ Tell Claude Code: `My Vercel deployment failed. Here's the error: [paste error]. Help me fix it.`

---

## The #1 Beginner Tip

When you get stuck, paste the EXACT error message into Claude Code. Don't try to describe the problem — just paste the error. Claude is better at fixing bugs than writing perfect code the first time. That's normal. Even professional developers spend most of their time debugging.

**You're not failing when you hit errors. You're doing it right.**
