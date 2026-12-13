Title: Claude Code: Sub Agents, Skills, MCP and Hooks
Date: 2026-04-06
Category: GenAI
Tags: GenAI, Claude-Code, LLM, agents, developer-tools
Slug: claude-code-sub-agents-skills-mcp-and-hooks
Status: published

![claude-code2]({static}/images/claude-code2.png)

## What is a sub agent?

A sub-agent is a specialised helper that Claude can give a task to. It runs in its own context window. It receives two things: a system prompt that sets its role, and a task description written by the main agent based on your request.

It does the reading and tool use on its own and returns only a summary. Use it when you need the answer and not the journey, such as "Which service handles refunds?" The main conversation does not see how it reached that answer.

### Built-in and custom sub agents

- **General purpose** — for tasks with several steps that need both research and action.
- **Explore** — for fast searching of a codebase.
- **Plan** — for research during plan mode before a plan is presented.

You can also create your own, with a custom prompt and a chosen set of tools.

### Hands-on: create a code reviewer

Sub agents are Markdown files with settings at the top (YAML frontmatter). The easiest way to make one is to ask Claude:

```
Create a code-reviewer subagent in .claude/agents/ that reviews code for bugs and readability. Make it read-only.
```

The file will look something like this:

```yaml
---
name: code-reviewer
description: Reviews code for bugs and readability. Use after code changes.
tools: Read, Grep, Glob
---
You are a code reviewer. Check the changed code for bugs,
unclear names and missing error handling.
Report each problem with its file and line. Do not edit files.
```

Save it in `.claude/agents/` for one project or `~/.claude/agents/` for all projects. If the folder did not exist when your session started, restart Claude Code. Then ask: "Use the code-reviewer subagent on my recent changes."

Two extra settings are useful:

- `memory: project` lets the sub agent remember things across conversations.
- `skills:` preloads the skills you list by name. Here the whole skill loads into the sub agent's context.

---

## What is a skill?

You may keep telling Claude your team's coding standards, how to format review comments, or how to write commit messages. A skill lets you explain it once.

Agent skills are folders of instructions, scripts, and resources that an agent can find and use. In Claude Code, the main file is `SKILL.md`. It includes a description that tells Claude when the skill applies.

At first, only the name and description of each skill are loaded. When your request matches, such as "review this pull request", Claude loads the full instructions. Your review checklist does not take up space while you are debugging.

### Where to keep skills

- **Personal skills** — `~/.claude/skills`. They follow you across all projects. Use them for your commit style, documentation format or how you like code explained.
- **Project skills** — `.claude/skills` in the repository. Anyone who clones it gets them. Use them for team standards, such as brand guidelines, fonts and colours for web design.

### Hands-on: create a skill

Each skill has its own folder with a `SKILL.md` file inside:

```bash
mkdir -p .claude/skills/pr-review
touch .claude/skills/pr-review/SKILL.md
```

Add this to the file:

```yaml
---
name: pr-review
description: Reviews pull requests against team standards. Use when asked to review a PR or code changes.
---
When reviewing:
1. Check for bugs and missing tests.
2. Check naming and readability.
3. Group feedback as Must fix, Should fix and Optional.
```

Run it by typing `/pr-review`, or just ask "Review this PR" and Claude will pick it up.

### CLAUDE.md, skills or slash commands?

- **CLAUDE.md** loads in every conversation. Use it for rules that always apply, such as "use TypeScript strict mode".
- **Skills** load only when relevant. Use them for task-specific knowledge.
- **Custom slash commands** are now part of skills. You can type `/name`, and Claude can also run either one when it recognises the situation. To stop Claude from running one on its own, add `disable-model-invocation: true` to its settings at the top of the file.

If you find yourself explaining the same thing again and again, turn it into a skill.

---

## What is MCP?

Model Context Protocol (MCP) is an open standard that connects Claude Code to external tools and data. Much of your context lives outside your code, in databases, work apps and public repositories.

For example, if your team manages projects in Linear, a Linear MCP server can bring in issue details. The Context7 server can provide up-to-date documentation for a library you use. You can browse many more at claude.com/connectors.

### Adding and managing servers

Add a server with the `claude mcp add` command. There are two main types:

- **HTTP servers** — remote services hosted by a provider and reached over the network.
- **STDIO servers** — local programs that run on your machine.

Inside a session, type `/mcp` to see connected servers, check their status, and disable the ones you do not need.

### Hands-on: MCP commands

```bash
# Remote (HTTP) servers
claude mcp add --transport http linear https://mcp.linear.app/mcp
claude mcp add --transport http context7 https://mcp.context7.com/mcp

# Local (stdio) server running your own script
claude mcp add --transport stdio my-tool -- python server.py

# Share a server with your team (writes .mcp.json)
claude mcp add --scope project --transport http linear https://mcp.linear.app/mcp

# Manage
claude mcp list
claude mcp get linear
claude mcp remove linear
```

Some services ask you to sign in. Type `/mcp` in a session to do that. A shared `.mcp.json` file looks like this:

```json
{
  "mcpServers": {
    "linear": {
      "type": "http",
      "url": "https://mcp.linear.app/mcp"
    }
  }
}
```

### Who can use a server?

- **Local scope** — only you, in the current project.
- **User scope** — you, across all projects.
- **Project scope** — saved in a `.mcp.json` file in version control, so teammates get the same servers.

### Keep your context light

Each connected server adds its tool names and instructions to your context, even when unused. Tool search is on by default, so the full tool definition stays out until Claude needs it. It is still good practice to disable servers you are not using.

If a service has a command-line tool, such as `gh` for GitHub or `aws` for AWS, it is often lighter on context. You can also pair an MCP server with a skill that teaches Claude how to use its tools well.

---

## What are hooks?

Hooks run your own commands at set points while Claude Code works. Their key strength is that they are deterministic: they run every time the event happens.

You can write "run Prettier after every file edit" in CLAUDE.md, and Claude will usually do it, but it may sometimes forget. A hook does not depend on Claude remembering.

Common uses:

- Formatting files after edits
- Logging commands for compliance
- Blocking dangerous actions, such as changing production files
- Sending a notification when a task is finished

### How hooks work

You set up hooks in a `settings.json` file. You choose an event, optionally add a matcher to say which tools it applies to, and give the command to run.

| Event | When it runs |
|---|---|
| `UserPromptSubmit` | When you send a prompt, before Claude reads it |
| `PreToolUse` | Before a tool is used |
| `PostToolUse` | After a tool finishes |
| `Notification` | When Claude sends a notification |
| `Stop` | When Claude finishes responding |

These are the most common events. Claude Code supports more, listed in the hooks reference.

### Example: automatic formatting

Add a `PostToolUse` hook with the matcher `Edit|Write`, so it runs after Claude edits or writes a file. Use the formatter your project needs, such as Prettier for TypeScript, `gofmt` for Go or Ruff for Python. The full setup below uses Prettier.

### Example: blocking risky actions

A `PreToolUse` hook receives the tool name and input as JSON through standard input. The exit code of your script decides what happens:

- **Exit code 0** — continue.
- **Exit code 2** — block the action. The error message goes back to Claude, so it knows why and can adjust.

You can use this to block writes to a production configuration folder, commands containing `rm -rf`, or direct commits to the main branch.

Any other exit code is a non-blocking error: you see it, but the action continues.

### Hands-on: set up both hooks

Save this script as `.claude/hooks/block-rm.sh`:

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command') || exit 2
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Blocked: rm -rf is not allowed in this project." >&2
  exit 2
fi
exit 0
```

Make it runnable:

```bash
chmod +x .claude/hooks/block-rm.sh
```

Then add both hooks to `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-rm.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "file=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown -- \"$file\""
          }
        ]
      }
    ]
  }
}
```

Both hooks need `jq` installed. To test formatting, ask Claude to edit a file and check the result. Files changed by shell commands such as `sed` do not trigger this hook. The blocking script is a simple example that only catches the exact text `rm -rf`, so do not treat it as full protection.

### Share hooks with your team

Hooks in `.claude/settings.json` belong to the project. Commit the file and your team gets the same hooks. Use the `CLAUDE_PROJECT_DIR` variable to point to scripts stored in the project, so they work from any folder. You edit hooks in the file itself; `/hooks` shows a read-only list so you can confirm they are loaded.

The rule is easy to remember: if something must happen every time, do not only ask for it in a prompt. Put it in a hook.

---

Claude Code is most useful when you guide it well. Plan before you code, review what it changes, and record what matters in CLAUDE.md. As your work grows, use sub-agents for side tasks, skills for repeated instructions, MCP for outside tools, and hooks for rules that must always run.
