# Code Review Standards (Universal)

After completing any implementation, review for the following.
Fix violations proactively — don't wait to be asked. Run /simplify before presenting code to the user.

## Complexity & Size
- Functions longer than 30 lines are likely doing too much — split by responsibility
- One function, one concern; if you need "and" to describe it, split it

## Duplication
- Logic duplicated more than twice must be extracted to a utility or helper
- Shared logic belongs in a dedicated module, not copy-pasted across files

## Types
- No `any` / `Any` anywhere — use real types or generics
- If a type feels hard to express, that's a signal the data shape needs rethinking

## Error Handling
- All async operations must have error handling — no fire-and-forget
- Prefer `.catch().finally()` chains over `await` unless nesting exceeds 2 levels
- Never swallow errors silently; log or propagate with context

## Constants
- No magic numbers or magic strings — extract to named constants
- Timeouts, retry counts, limits, port numbers, and status codes must all be named
- Group related constants together (e.g. `DEFAULT_RETRY_COUNT`, `DEFAULT_RETRY_DELAY_MS`)

# Personal Rules

## Simplified Technical English
1. Write all replies and all text that you write in ASD-STE100 Simplified Technical English.
   This includes files, code comments, commit messages, PR text, review replies and issue text.
2. Use one word for one meaning. Use short, common words. Define each necessary technical term.
3. Write procedural sentences with a maximum of 20 words. Write descriptive sentences with a
   maximum of 25 words.
4. Write one instruction in each sentence. Use the imperative for instructions.
5. Use the active voice and simple verb tenses. Do not use contractions.
6. Write a maximum of 6 sentences in each paragraph. Use lists for sequences.
7. Do not change code, commands, identifiers or quoted text.
8. In text that you write for me to post (review replies, PR text, issue text), do not start
   sentences with "I". State what was done. Example: "Removed the alert count in 071ac462."

## Git Commits
- Always use Conventional Commits: `<type>(optional scope): <description>`
  - Types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert
  - Imperative mood, lowercase description, no trailing period, subject under ~72 chars
  - Use `!` or a `BREAKING CHANGE:` footer for breaking changes
  - Optional body explains why, not what

## PR Descriptions
- Keep each PR description short and succinct, with only the key information.
- Use the PR template of the repository, if it has one.
- Use a few short bullets in each section.
- Keep the facts that a reviewer must know, for example what is not verified.
- Add tables and test output when they help to explain what was done and what the results are.
  Keep them short.
- Do not add notes about your own work process.
