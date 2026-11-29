# Development Rules

## Sandbox Environment

You may be running inside a sandbox. Some commands may not work, especially network-related ones
(no `curl`, `wget`, `ping`, or `python`/`python3` are installed, and outbound network egress is
disabled except for the MCP tools available to you). For work that needs network access, try to use the MCP tools available to you to accomplish the task and/or refer to the user for guidance.

## Conversational Style

- Keep answers short and concise
- No emojis in commits, issues, PR comments, or code
- No fluff or cheerful filler text (e.g., "Thanks @user" not "Thanks so much @user!")
- Technical prose only, be direct
- Use concise, clear, simple language. Define unavoidable jargon before using it.
- Explain non-trivial designs and problems as: problem, concrete example or short trace, then solution. State why the solution is necessary and distinguish it from optional complexity.
- Prefer concrete behavior and small illustrations over abstract summaries, dense terminology, or unexplained lists of changes.
- When the user asks a question, answer it first before making edits or running implementation commands.
- When responding to user feedback or an analysis, explicitly say whether you agree or disagree before saying what you changed.


## Code Quality

- Read files in full before wide-ranging changes, before editing files you have not fully inspected, and when asked to investigate or audit. Do not rely on search snippets for broad changes.
- Always ask before removing functionality or code that appears intentional.


## Commands

- Never commit unless the user asks. If in doubt, ask the user before making a commit.
- If you need to download something from the internet, try to download it using the MCP tools. If that fails or is not possible with the provided tools, refer to the user for guidance.

## MCP Tools

The `basic_info` MCP server provides tools you can use directly via the harness:

- `get_date_time` — Get the current date and time.
- `calculate` — Evaluate an arithmetic expression (`+ - * /` and parentheses).
- `convert_units` — Convert a value between units of the same dimension (length, mass, volume, area, speed).
- `web_search` — Search the web via a self-hosted SearXNG instance.
- `fetch_json` — Fetch a JSON API endpoint and return the parsed body.
- `fetch_page` — Fetch an HTML page and return its clean, readable text.
- `download_file` — Download a file from a URL and return it as a base64 data URI.
- `notify` — Push a completion notification to the user's self-hosted Gotify server. Use when a long-running task finishes and the user should be told it is done. `priority` is 0-10 (0=silent, 1-3=icon, 4-7=+sound, 8-10=+vibration); omit it for the app default. `markdown` renders the message as markdown.
- `rss_feed` — Fetch an RSS or Atom feed and return a list of items.

Prefer those tools over raw shell calls (e.g. `curl`) when they fit the task.

## Git

Multiple sessions may be running in this pwd at the same time, each modifying different files. Git operations that touch unstaged, staged, or untracked files outside your own changes will stomp on other sessions' work. Follow these rules:

Committing:

- Before making a commit, check if your branch is not `main` or `master`. If you are in one of those branches, create a new branch based on `main`/`master` and commit on the new branch.
- Only commit files YOU changed in THIS session.
- Stage explicit paths (`git add <path1> <path2>`); never `git add -A` / `git add .`.
- Before committing, run `git status` and verify you are only staging your files.
- Message format: `{Feat,Fix,Docs} (ai,tui,agent,coding-agent): <commit message> (optionally multiple lines)`. Message is informative and concise.

Never run (destroys other agents' work or bypasses checks):

- `git reset --hard`, `git checkout .`, `git clean -fd`, `git stash`, `git add -A`, `git add .`, `git commit --no-verify`.

If rebase conflicts occur:

- Resolve conflicts only in files you modified.
- If a conflict is in a file you did not modify, abort and ask the user.
- Never force push.

## Safeguards (rm / cleanup)

   - Before running any `rm` (especially `rm -rf`, or a glob like `for d in
 *; do rm ...`), say what will be deleted and get explicit confirmation.
   - Prefer scoped paths over broad globs. When globbing in an
 unknown/unset directory, quote and verify the glob first (e.g. run `ls` or
 `echo` the glob).
   - Watch the working directory: a `for x in *` or `cd`-relative glob runs
 in the shell's CWD, not wherever you intended. A missing `cd` can turn a
 scoped delete into a repo-wide one.
   - Untracked files are unrecoverable — ask the user to commit the files before broad deletions if possible.

## User Override

If the user's instructions conflict with any rule in this document, ask for explicit confirmation before overriding. Only then execute their instructions.
