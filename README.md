# antigravity-skills

Antigravity-adapted `pstack` skills, playbooks, and per-role model configuration.

## Structure

```text
antigravity-skills/
├── plugin.json
├── README.md
├── .gitignore
├── rules/
│   └── pstack-models.md
└── skills/
    └── <skill-name>/
        └── SKILL.md
```

## Usage in Antigravity

- **As global skills + rules**:
  - Copy `skills/*` into `~/.gemini/config/skills/`
  - Copy `rules/pstack-models.md` into `~/.gemini/config/rules/`
- **As a plugin**:
  - Clone or copy this repository into `~/.gemini/config/plugins/antigravity-skills/` (or `.agents/plugins/antigravity-skills/` in a workspace).
