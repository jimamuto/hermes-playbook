# Hermes Playbook

Personal playbook, scripts, and workflows for working with Hermes AI agent.

---

## Best Practices

### 1. Be Explicit About File Paths
- Always give full paths: `/mnt/c/Users/onyan/Downloads/file.pdf`
- Windows paths via WSL: `/mnt/c/` maps to `C:\`

### 2. State Intent First, Details Second
- Good: `Fix the bug in this Python script where it crashes on empty input: /path/to/script.py`
- Bad: `It crashes.`

### 3. One Task Per Message
- Dumping 5 unrelated tasks in one message leads to missed items.
- Exception: batching similar things is fine.

### 4. Use Todo Lists for Multi-Step Tasks
- Saying "make a todo list for this" lets Hermes track progress across turns.

### 5. Correct Mistakes Immediately
- Hermes does not remember mistakes across sessions unless you save them.

### 6. Save Durable Facts to Memory
- Say "remember that I prefer X" or "save this to memory".
- Do NOT save: bug numbers, commit SHAs, temporary status.

### 7. Use Skills Deliberately
- Ask for skills by name: `use the github-pr-workflow skill`
- Disabled skills can be re-enabled if needed.

### 8. Give Access, Not Descriptions
- Say: `check /mnt/c/Users/onyan/file.txt`
- Not: paste file contents into chat (wastes tokens).

### 9. Prefer Scripts Over One-Offs
- Scripts are reusable and schedulable.
- One-offs are fine for exploration.

### 10. Check Before Destructive Operations
- Hermes will usually ask before `rm` or `mv` that overwrites.
- Say "show me the command first" if unsure.

### 11. WSL-Specific Tips
- Windows apps (Word, etc.) lock files with `~$`. Close them first.
- Use `/mnt/c/` consistently for Windows paths.

### 12. Keep Sessions Focused
- Context is finite. Switch topics completely? Consider `/new` to start fresh.

---

## Structure

```
hermes-playbook/
├── README.md          # This file
├── scripts/           # Automation scripts
├── workflows/         # Documented workflows
├── configs/           # Configs and custom prompts
└── notes/             # Random learnings
```

---

## Quick Links

- Scripts: `./scripts/`
- Workflows: `./workflows/`
- Notes: `./notes/`
