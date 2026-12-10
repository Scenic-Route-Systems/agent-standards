# agent-standards

A collection of agent standards, built up over time within my personal and professional use cases.

Many of the files are layered and additive, like including both `frameworks/tailwind.md` and `frameworks/tailwind-daisyui.md`.

Note that several of the Markdown files are currently empty. I'm adding them as placeholders so that they're dynamically picked up (see below) in the future, rather than having to retroactively update projects once the files have content.

For OpenCode within a specific project, commit an `opencode.json` file. For Claude Code, `.claude/settings.json`. Either can load the generic guidance, plus any relevant language and framework files.

## Example Files

`examples/` contains Claude Code and OpenCode settings files for various stacks. Use them as a reference and modify as necessary for your own project.

### AGENTS.md Generation Script

Alternatively, `update_agents_md.sh` assembles an `AGENTS.md` file, which can be directly committed in your project root. It contains a list of this repository's Markdown files, as well as the ability to include project-specific guidance using a `PROJECT.md` file.

This approach is not fully automated, in that the script needs to be rerun periodically to pick up changes. But for harnesses like Pi, which do not support structured settings, this approach is easier than alternatives.

Note that you'll need to `chmod +x update_agents_md.sh` in order for the script to be executable in your project.