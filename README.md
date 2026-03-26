# Tribu AI Skills

Custom skills for Paperclip agents at Tribu AI.

## Skills

| Skill | Description |
|-------|-------------|
| [cold-email-personalization](./cold-email-personalization/) | Research-driven cold email system with personalization, QA checklists, and scoring rubrics |
| [frontend-design](./frontend-design/) | Production-grade frontend interfaces with high design quality |

## Usage

### In Paperclip
Paste the GitHub URL of a skill folder into the Skills library "Add" bar:
```
https://github.com/elmanGSB/tribu-skills/tree/main/cold-email-personalization
```

### In Claude Code
```bash
# Clone and symlink
git clone https://github.com/elmanGSB/tribu-skills.git
ln -s $(pwd)/tribu-skills/cold-email-personalization ~/.claude/skills/cold-email-personalization
```
