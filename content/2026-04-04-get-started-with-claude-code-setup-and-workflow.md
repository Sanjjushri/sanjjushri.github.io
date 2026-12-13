Title: Get Started With Claude Code: Setup and Workflow
Date: 2026-04-04
Category: GenAI
Tags: GenAI, Claude-Code, LLM, agents, developer-tools
Slug: get-started-with-claude-code-setup-and-workflow
Status: published

![claude-code-0]({static}/images/claude-code-0.png)

Claude Code is an AI coding tool from Anthropic. It reads your codebase, edits files, runs commands, and works with the developer tools you already use. The goal is simple: to help you get work done faster.

Unlike a chat assistant, it works as an AI agent: it acts directly on your files and terminal, then uses the results to decide its next step. It asks for permission based on the mode you choose, and it can still make mistakes, so check its work.

## Installing in the terminal

On macOS, Linux or WSL:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

You can also use Homebrew (`brew install --cask claude-code`) or WinGet (`winget install Anthropic.ClaudeCode`). Keep in mind that these two do not update automatically.

Next, go to your project folder and type `claude`. On the first run, you choose a colour theme and sign in. You can use a Claude account such as Pro, Max, Team or Enterprise, or use an API key. If your company has an Enterprise account, choose that option.

Claude Code can access the folder you start it in, along with all its subfolders. Choose that folder with care.

Other options: install the Claude Code extension in VS Code or the plugin in JetBrains, select Code in the Claude desktop app, or go to claude.ai/code (GitHub repositories only). The terminal gets new features first.

## Hands-on: your first five minutes

Run these in your terminal:

```bash
claude --version  # check that it is installed
claude doctor     # check for setup problems
cd my-project     # go to your project
claude            # start a session
claude update     # update a native install
```

## Where Claude Code keeps its files

This map shows the files used in this series. You do not need all of them on day one. Create them as you need them.

```
my-project/
├── CLAUDE.md                        # project memory (article 2)
├── .mcp.json                        # shared MCP servers (article 3)
└── .claude/
    ├── settings.json                # hooks and shared settings (article 3)
    ├── agents/
    │   └── code-reviewer.md         # sub agent (article 3)
    ├── skills/
    │   └── pr-review/
    │       └── SKILL.md             # skill (article 3)
    └── hooks/
        └── block-rm.sh              # hook script (article 3)

~/.claude/                           # personal, for all your projects
├── CLAUDE.md
├── settings.json
├── agents/
└── skills/
```

## Choose how much control you want

Terminal sessions start in auto mode by default. Press Shift + Tab to move between modes.

- **Manual mode** — Claude asks before it edits a file or runs a command, except for a built-in set of read-only commands such as `ls` and `git status`.
- **Accept edits mode** — File edits and common file commands such as `mkdir`, `mv` and `rm` are approved automatically. Other commands still ask.
- **Auto mode** — Claude works without routine permission prompts while a background safety check screens most actions. If something is blocked, Claude usually finds a safer way or asks you.
- **Plan mode** — Claude reads files and runs commands to study your code, then prepares a plan without editing your source files. Use it for complex changes.

## The workflow: Explore, Plan, Code, Commit

Many people ask Claude to write code right away. This often leads to a lot of correction later. A better way is to follow four steps: explore, plan, code and commit.

### Step 1 and 2: Explore and plan

Plan mode is the fastest way to do both. For example:

> I need to add WebP conversion to our image upload pipeline. Figure out where it should happen, whether we need new dependencies and how to approach it.

Claude reads the related files, searches the web if needed and suggests a plan. Read it carefully. Ask for changes or additions until it matches what you want. This is the best time to correct the direction, because no code has been written yet.

### Step 3: Code

When the plan looks right, select one of the Yes options. Claude then works through the items one by one. The option you pick sets the permission mode: one asks you before each edit, and the other runs in auto mode (or accepts edits automatically if auto mode is not available to you).

Claude also needs to know what a correct result looks like. Say this clearly in your plan. These things help:

- **The right tools.** For web interfaces, the Claude in Chrome extension lets Claude Code control a browser tab and test the screen.
- **A test suite.** Claude can check its work against your tests and can even write tests. Make sure you and your team trust those tests, or a passing result may mean nothing.
- **Saved lessons.** If Claude keeps hitting the same problem, ask it to save the solution in your CLAUDE.md file (explained in article 2).

### Step 4: Commit

Test the result yourself. Before you commit, get a fresh review of the code. You can do this in three ways.

**Option 1: Ask in plain words**

Claude Code has a built-in sub agent, so no setup is needed.

```
Use a subagent to review my changes for bugs and readability. Report problems, but don't fix anything yet.
```

**Option 2: Use the built-in command**

```
/code-review
```

**Option 3: Create your own reviewer (optional)**

Use this if your team wants the same checks every time.

```
Create a code-reviewer subagent in .claude/agents/ that reviews code for bugs and readability. Make it read-only.
```

If the `.claude/agents/` folder is new, restart Claude Code. Then type:

```
Use the code-reviewer subagent on my recent changes.
```

After fixing any real problems, ask Claude to commit:

```
Write a commit message in the style of our recent commits, then commit.
```

Check the result and push it with Git:

```bash
git status
git log --oneline -5
git push
```

If you'd rather commit yourself, run these before pushing:

```bash
git diff
git add -A
git commit -m "Describe your change"
```

`git add -A` includes every changed file, so check `git status` first.

---

You now know how to set up Claude Code and follow the explore, plan, code and commit workflow. In the next article, we look at how to review its code and manage its context.
