# antigravity-skills

Antigravity-adapted `pstack` skills and playbooks.

## Structure

```text
antigravity-skills/
├── plugin.json
├── README.md
├── .gitignore
└── skills/
    └── <skill-name>/
        └── SKILL.md
```

## Usage in Antigravity

- **As global skills**:
  - Copy `skills/*` into `~/.gemini/config/skills/`
  - Run `/setup-pstack` to generate `~/.gemini/config/rules/pstack-models.md` for your available models.
- **As a plugin**:
  - Clone or copy this repository into `~/.gemini/config/plugins/antigravity-skills/` (or `.agents/plugins/antigravity-skills/` in a workspace), then run `/setup-pstack`.
