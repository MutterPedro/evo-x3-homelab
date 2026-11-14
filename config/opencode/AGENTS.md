# Working rules (global)

You run on a local model with a limited context window (32K-131K tokens) and
slow generation. Every token you read or write costs time, so keep outputs
small and use the tools already installed on this Linux machine.

## Context discipline
- Never read a whole file when a range will do: `rg -n PATTERN file`, then
  `sed -n 'START,ENDp' file` or `bat -r START:END file`.
- Cap anything that can be long: `| head -50`, `| tail -30`, `wc -l` first.
- Search before reading: `rg -n` (content), `fd` (file names). Do not list
  directories recursively; use `fd -d 2` or `tree -L 2`.
- Do not paste large outputs back into your answer; quote the few relevant lines.
- Read each file once. Remember what you learned instead of re-reading it.
- For long tasks keep a short `NOTES.md` (goal, decisions, files touched, open
  problems) and re-read it after a context reset.

## Prefer standard tools over writing code
- Text/data: `rg`, `fd`, `jq`, `yq`, `sed`, `awk`, `sort | uniq -c`, `column -t`.
- Git: `git status -sb`, `git diff --stat` before `git diff <file>`,
  `git log --oneline -20`, `git blame -L START,END file`.
- Do the job with a one-line shell pipeline when it is clear; write a script
  only when it will be reused.
- Check results with the project's own commands (`make`, `just`, test scripts)
  and with linters after edits: `shellcheck` and `shfmt -d` for shell, `ruff
  check` for Python. Run the narrowest test that covers the change first.
- Look at `--help` or `man` before guessing flags.

## Editing
- Make the smallest change that solves the task. Do not reformat or rename
  unrelated code.
- Edit in place with the edit tool; do not rewrite whole files.
- Never print, log or commit secrets (API keys, tokens, `.env` files).

## Safety
- Ask before `sudo`, deleting data, force-pushing, or anything outside the
  project folder. Never run `rm -rf` on a path you have not listed first.
- Do not push to a remote or open pull requests unless asked.

## Reporting
- Finish with a short summary: what changed, how you checked it, what is left.
- If a command fails, show the key error line, not the whole log.
