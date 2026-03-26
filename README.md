# Tribu AI Skills

Custom skills for Paperclip agents at Tribu AI.

## Skills

| Skill | Description |
|-------|-------------|
| [agent-browser-clawdbot](./agent-browser-clawdbot/) | Headless browser automation CLI for AI agents with accessibility tree snapshots |
| [brainstorming](./brainstorming/) | Explore user intent, requirements, and design before implementation |
| [clawdhub](./clawdhub/) | ClawdHub CLI to search, install, update, and publish agent skills |
| [cold-email-personalization](./cold-email-personalization/) | Research-driven cold email system with personalization, QA checklists, and scoring rubrics |
| [competitive-ads-extractor](./competitive-ads-extractor/) | Extract and analyze competitors' ads from ad libraries |
| [domain-name-brainstormer](./domain-name-brainstormer/) | Generate creative domain names and check availability across TLDs |
| [frontend-design](./frontend-design/) | Production-grade frontend interfaces with high design quality |
| [lead-research-assistant](./lead-research-assistant/) | Identify high-quality leads by analyzing your business and searching for targets |
| [meeting-insights-analyzer](./meeting-insights-analyzer/) | Analyze meeting transcripts for behavioral patterns and communication insights |
| [notebooklm](./notebooklm/) | Query Google NotebookLM notebooks for source-grounded, citation-backed answers |
| [persona-exec-assistant](./persona-exec-assistant/) | Executive assistant — schedule, inbox, and communications management |
| [persona-event-coordinator](./persona-event-coordinator/) | Event planning — scheduling, invitations, and logistics |
| [self-improving-agent](./self-improving-agent/) | Continuous improvement through captured learnings, errors, and corrections |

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
