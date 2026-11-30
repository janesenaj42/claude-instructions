# Claude instructions

Personal instructions for Claude Code, shared between computers.

## Set up a computer

1. Clone the repository:

   ```
   git clone https://github.com/janesenaj42/claude-instructions.git ~/.claude/claude-instructions
   ```

2. Add this line to `~/.claude/CLAUDE.md`:

   ```
   @~/.claude/claude-instructions/CLAUDE.md
   ```

## Files

`CLAUDE.md` imports the rules that apply to all projects. Each rule is in one file in `rules/`.

| File in `rules/` | Subject | Loads in all projects |
|---|---|---|
| `code-review.md` | Code review standards | Yes |
| `simplified-technical-english.md` | Language of replies and written text | Yes |
| `git-commits.md` | Commit messages | Yes |
| `pr-descriptions.md` | Pull request descriptions | Yes |
| `java.md` | Java and Spring Boot | No |
| `python.md` | Python and FastAPI | No |
| `react.md` | React and TypeScript | No |

To use a language file in a project, copy it to the `.claude/rules/` folder of that project.
The `paths` field at the top of the file limits the rules to files of that type.

To add a rule for all projects, add a file in `rules/`. Then add its import line to `CLAUDE.md`.

## Update

- Get changes: `git -C ~/.claude/claude-instructions pull`
- Share changes: commit them, then push.

This repository is public. Do not add secrets or private project details.
