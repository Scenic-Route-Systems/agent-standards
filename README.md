# agent-standards

A collection of agent standards, built up over time within my personal and professional use cases.

Note that several of the Markdown files are currently empty. I'm adding them as placeholders so that they're dynamically picked up (see below) in the future, rather than having to retroactively update projects once the files have content.

For OpenCode within a specific project, commit an `opencode.json` file. For Claude Code, `.claude/settings.json`. It can load the generic guidance, plus any relevant language and framework files. Note that many of the files are layered and additive, like including both `frameworks/tailwind.md` and `frameworks/tailwind-daisyui.md`.

## Example Files

### Java + Spring + Maven:

**.claude/settings.json**
```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|clear|compact",
        "hooks": [
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/general.md || echo 'WARNING: shared standard general.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/development.md || echo 'WARNING: shared standard development.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/languages/java.md || echo 'WARNING: shared standard languages/java.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/maven.md || echo 'WARNING: shared standard frameworks/maven.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/spring.md || echo 'WARNING: shared standard frameworks/spring.md could not be fetched. Tell the user before starting work.'"
          }
        ]
      }
    ]
  }
}
```

### Python + Django + htmx + Alpine.js + Tailwind + daisyUI:

**opencode.json**
```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/general.md",
    "https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/development.md",
    "https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/languages/html-css-js.md",
    "https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/languages/python.md",
    "https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/daisy.md",
    "https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/django.md",
    "https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/django-htmx-alpinejs.md",
    "https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/django-tailwind-cli.md",
    "https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/htmx-alpinejs.md",
    "https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/tailwind.md",
    "https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/tailwind-daisyui.md"
  ]
}
```

**.claude/settings.json**
```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|clear|compact",
        "hooks": [
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/general.md || echo 'WARNING: shared standard general.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/development.md || echo 'WARNING: shared standard development.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/languages/html-css-js.md || echo 'WARNING: shared standard languages/html-css-js.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/languages/python.md || echo 'WARNING: shared standard languages/python.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/daisy.md || echo 'WARNING: shared standard frameworks/daisy.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/django.md || echo 'WARNING: shared standard frameworks/django.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/django-htmx-alpinejs.md || echo 'WARNING: shared standard frameworks/django-htmx-alpinejs.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/django-tailwind-cli.md || echo 'WARNING: shared standard frameworks/django-tailwind-cli.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/htmx-alpinejs.md || echo 'WARNING: shared standard frameworks/htmx-alpinejs.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/tailwind.md || echo 'WARNING: shared standard frameworks/tailwind.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/tailwind-daisyui.md || echo 'WARNING: shared standard frameworks/tailwind-daisyui.md could not be fetched. Tell the user before starting work.'"
          }
        ]
      }
    ]
  }
}
```

### Python + Django + Bootstrap:

**.claude/settings.json**
```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|clear|compact",
        "hooks": [
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/general.md || echo 'WARNING: shared standard general.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/development.md || echo 'WARNING: shared standard development.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/languages/html-css-js.md || echo 'WARNING: shared standard languages/html-css-js.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/languages/python.md || echo 'WARNING: shared standard languages/python.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/bootstrap.md || echo 'WARNING: shared standard frameworks/bootstrap.md could not be fetched. Tell the user before starting work.'"
          },
          {
            "type": "command",
            "timeout": 15,
            "command": "curl -fsSL --max-time 10 https://raw.githubusercontent.com/Scenic-Route-Systems/agent-standards/main/frameworks/django.md || echo 'WARNING: shared standard frameworks/django.md could not be fetched. Tell the user before starting work.'"
          }
        ]
      }
    ]
  }
}
```
