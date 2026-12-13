Title: Claude Code: Review, Context and Memory
Date: 2026-04-05
Category: GenAI
Tags: GenAI, Claude-Code, LLM, agents, developer-tools
Slug: claude-code-review-context-and-memory
Status: published

![claude-code1]({static}/images/claude-code1.png)

Claude gives you a summary when it finishes a task. That summary can be completely true and still leave out changes you would want to know about. Also, the session that wrote the code is not the best judge of it. So check every important change twice: read it yourself, then ask for a fresh review.

## Check 1: Read the diff

A diff shows the lines removed and added in each file. Run this command:

```
/diff
```

It shows your uncommitted changes, and can also show what Claude changed in each turn. If the list opens above the prompt, move with the arrow keys and press Enter to open a file. If it opens as a side panel, click a file. The panel hides test files and generated files until you click their count line. New files not yet added to Git appear as untracked without their contents, so open them in your editor.

Look for three things every time:

- Changes you did not ask for, such as a changed setting or a rewritten helper function.
- Weaker tests that were skipped, deleted or relaxed until they passed.
- New packages and hard-coded values, such as a library added for one function or a key written into the code.

### An example

You ask Claude to add validation to a signup form: check the email format, require a password of at least 8 characters and show error messages under the fields. Claude reports that the work is done and all tests pass. Eight files have changed. You do not need to study every line. Start with the file names, then compare what was removed and added. Files such as a changed test or an edited configuration file deserve a second look.

```
src/
├── components/
│   ├── SignupForm.tsx           # changed
│   └── SignupForm.test.tsx      # changed: check this
├── lib/
│   ├── validate.ts              # new
│   └── validate.test.ts         # new
├── styles/
│   └── form.css                 # changed
└── config.ts                    # changed: check this
package.json                     # changed: check this
package-lock.json                # changed
```

### Undoing a wrong change

If the whole change is wrong, run `/rewind`, or press Esc twice on an empty prompt. Pick the prompt that caused the change and choose Restore code and conversation.

Rewind reverses edits made with Claude's file editing tools, including later changes that commands made to those same files. It does not reverse files changed only by commands, such as a package installation.

## Check 2: Get a second opinion

A long session carries all its earlier reading and decisions. A reviewer should not carry that history. This command starts a review with a clean context:

```
/code-review
```

It runs in the background for a few seconds or minutes, then reports what it found. It does not edit anything unless you ask. It counts towards your usage, so save it for changes that need it. You can also ask in plain words: "Review the changes you just made. Report problems, but don't fix anything yet." If Claude only replies in the chat without starting a review, run the command yourself.

For the signup form, the review found four issues:

- A test was skipped and another was weakened, so a form with empty values could still pass.
- The email check did not remove extra spaces.
- The API address was fixed to a local development server, so a live app would send signups to the wrong place.
- The error text used a fixed colour code instead of the project's colour variable.

### Sort the findings

Not every finding needs a fix right away. Put each into one of three groups.

- **Fix now** — The problem is real and important. The weakened test and the local address belong here.
- **Ask why** — You cannot confirm it, or it looks wrong. In this example, the code already called `trim()`, so the email finding was doubtful. A reviewer can also miss things.
- **Leave it for later** — The problem is real but small, like the colour variable.

To question a finding, quote it back: "You said the email check doesn't trim spaces, but line 4 calls `trim()`. Check again."

When you ask for a fix, ask for proof too: "Restore the original test, run the tests and show me the output." If the fix becomes large, review it again.

If the reviewer keeps raising the same issue, write a rule for it in CLAUDE.md.

## Manage the context window

Context is Claude's working memory. Every message you send, every file it reads, every command it runs and every result it gets takes up space. That space is limited, so it pays to use it well.

### Commands that help

- `/context` — shows how full the window is, what is using the most space and a visual breakdown.
- `/compact` — summarises the conversation. It keeps important details, removes unneeded tool results and frees space.
- `/clear` — removes the conversation and starts fresh.

When the window is nearly full, Claude compacts it automatically. A summary can lose some details from the earlier conversation.

As a rule, use `compact` when you are still working on the same feature and need more room. Use `clear` when you finish and start something new, so the old discussion does not influence the new work.

### Ways to save space

**Be specific.** A very short prompt can cost more in the long run, because Claude has to search and guess. One or two extra sentences can save a lot of space.

**Turn off what you do not need.** By default, a connected MCP server loads only its tool names and instructions, and full tool details load when needed. Each server still takes some space, so turn off the ones unrelated to your project.

**Use skills and sub agents.** Skills load only when needed, and sub agents work in their own separate memory.

## What is CLAUDE.md?

CLAUDE.md solves this. It is a Markdown file placed in the root folder of your project. Claude Code reads it at the start of every session and adds its contents to your prompt. Think of it as an onboarding note for your codebase.

Some projects use an AGENTS.md file instead. By default, Claude Code reads it when there is no CLAUDE.md or CLAUDE.local.md in your working folder or above it.

Run `/init` to have Claude create one from your code. A simple file may look like this:

```markdown
# Project
This is a Next.js 15 app using the App Router, Tailwind, and Drizzle ORM.

# Commands
- Dev server: `pnpm dev`
- Run tests: `pnpm test`
- Lint: `pnpm lint`

# Code Style
- Use 2-space indentation
- Prefer named exports
- All API routes go in app/api/
- Use server actions instead of API routes where possible

# Project docs
See @README.md for the project overview.
```

### Levels of memory files

- **Project file** — Stored in the project root. Add it to version control so the whole team can use it.
- **User file** — Stored in your personal Claude folder. It is only for you and applies to all your projects. Put personal preferences here, such as how you like code comments.

### Tips for a good CLAUDE.md

- When you correct Claude on something lasting, such as "always use Server Actions", ask it to save that to memory.
- To point Claude to a project document, use the `@` symbol with the file path.
- Consider starting a project without the file. Watch where you keep correcting Claude, then add only those points. This keeps the file short and useful.

The project file is `./CLAUDE.md` and your personal file is `~/.claude/CLAUDE.md`. A file imported with `@` loads in every session, so import only what Claude always needs.

---

Review every important change and keep your context clean. In the next article, we go further with sub agents, skills, MCP and hooks.
