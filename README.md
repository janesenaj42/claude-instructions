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

## Update

- Get changes: `git -C ~/.claude/claude-instructions pull`
- Share changes: commit them, then push.

## Language files

`CLAUDE.java.md`, `CLAUDE.python.md` and `CLAUDE.react.md` do not load through the line above.
Copy or import the necessary file in a project.

This repository is public. Do not add secrets or private project details.
