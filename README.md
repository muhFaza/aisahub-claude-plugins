# aisahub-claude-plugins

Claude Code plugins for Aisahub team standards enforcement.

## Plugins

### claudemd-checker

Interactive CLAUDE.md auditor and scaffolder. Audits existing CLAUDE.md files section-by-section against a golden reference standard, with auto-fix and negotiation.

**Commands:**
- `/check-claudemd [path]` — Audit an existing CLAUDE.md
- `/create-claudemd [path]` — Scaffold a new CLAUDE.md from scratch

**Features:**
- Section-by-section walkthrough (not a one-way dump)
- Auto-detect tech stack (Django, React, monorepo, etc.)
- Auto-apply accepted suggestions immediately
- Reject and negotiate — offers lighter alternatives
- Stack-specific checks (Django commands, React patterns, monorepo coordination)
- File path verification (checks that referenced paths actually exist)
- Monorepo support (audits root and sub-project CLAUDE.md files)

## Installation

### Marketplace (Recommended)

1. Add the marketplace to your Claude Code settings (`~/.claude/settings.json`):

```json
{
  "extraKnownMarketplaces": {
    "aisahub-claude-plugins": {
      "source": {
        "source": "github",
        "repo": "muhFaza/aisahub-claude-plugins"
      }
    }
  }
}
```

2. Install the plugin:

```
/plugin install claudemd-checker@aisahub-claude-plugins
```

3. Verify installation — `/check-claudemd` should appear as an available command.

### Local Installation (Alternative)

1. Clone the repo:
```bash
git clone https://github.com/muhFaza/aisahub-claude-plugins.git
```

2. Symlink to your local plugins directory:
```bash
# macOS/Linux
ln -s /path/to/aisahub-claude-plugins ~/.claude/plugins/local/claudemd-checker

# Windows (run as admin)
mklink /D "%USERPROFILE%\.claude\plugins\local\claudemd-checker" "C:\path\to\aisahub-claude-plugins"
```

3. The plugin should be detected on next Claude Code session.

## Usage

### Auditing an Existing CLAUDE.md

```
/check-claudemd
```

This will:
1. Find CLAUDE.md files in your project
2. Detect your tech stack and confirm with you
3. Walk through each section, comparing against the golden reference
4. For each finding: accept, reject, or discuss
5. Auto-apply accepted changes
6. Produce a summary report

### Creating a New CLAUDE.md

```
/create-claudemd
```

This will:
1. Detect your tech stack
2. Propose an outline of sections
3. Generate each section by exploring your codebase
4. Present each section for approval
5. Write the completed file

### Auditing a Specific File

```
/check-claudemd octos-be/CLAUDE.md
```

## What Gets Checked

The golden reference defines 12 sections:

| # | Section | Status |
|---|---------|--------|
| 1 | Opening Header | Required |
| 2 | Build/Test/Lint Commands | Required |
| 3 | Architecture Overview | Required |
| 4 | Project Structure | Required |
| 5 | Key Patterns | Required |
| 6 | Code Style | Required |
| 7 | Key Entry Points | Recommended |
| 8 | Environment Variables | Required |
| 9 | Domain Model | Recommended |
| 10 | Gotchas & Quirks | Recommended |
| 11 | Deep Dive Docs | Conditional |
| 12 | Common Tasks | Recommended |

Plus meta-quality checks: file length, path verification, command plausibility, and rules overlap detection.

## Customizing the Standard

The golden reference lives at `skills/claudemd-standards/references/golden-reference.md`. To customize for your team:

1. Fork this repo
2. Edit the golden reference sections, quality bars, and checks
3. Add or modify stack references in `skills/claudemd-standards/references/`
4. Update your marketplace source to point to your fork

## License

MIT
