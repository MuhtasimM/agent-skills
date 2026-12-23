# agent-skills

Shared agent skills for Claude Code and Codex.

| Skill | What it does |
| --- | --- |
| `multi-code-review` | Pre-merge review by two agents per model: behavior (correctness, security, performance) and design (architecture, readability, cutting unneeded code). Changes to access rules get a separate security agent. In T3 Code it runs them on Claude Opus 5.5 (Claude subscription), GPT-6.3 Astra (Codex subscription), or both, at high effort. |
| `council` | Say 'council' for review or feedback from Claude Opus 5.5 and GPT-6.1 Sol delegates, repeated until both are satisfied. |
| `modernize` | Brings an old PR up to date: checks the idea still belongs, then rebases, recommends a rework, or recommends closing. |
| `pr` | Writes a PR title and body: a visual Summary, before/after Evidence (with screenshot uploads for UI changes), and Merge Danger. Based on [mattpocock/skills](https://github.com/mattpocock/skills). |

## Install

One line, on any machine with git:

```sh
curl -fsSL https://raw.githubusercontent.com/MuhtasimM/agent-skills/main/install.sh | bash
```

This clones the repo to `~/.agent-skills` and symlinks each skill into `~/.claude/skills` and `~/.codex/skills`. Restart your agent afterwards.

Or clone it wherever you like and run the script from there:

```sh
git clone https://github.com/MuhtasimM/agent-skills.git
cd agent-skills
./install.sh
```

## Options

```sh
./install.sh multi-code-review  # only the named skills
./install.sh --copy             # copy files instead of symlinking
./install.sh --uninstall        # remove what the script installed
```

Through curl, pass options after `bash -s --`:

```sh
curl -fsSL https://raw.githubusercontent.com/MuhtasimM/agent-skills/main/install.sh | bash -s -- multi-code-review
```

Environment variables:

- `AGENT_SKILLS_HOME`: where the curl install clones the repo (default `~/.agent-skills`).
- `AGENT_SKILLS_TARGETS`: space-separated skill directories to install into (default `~/.claude/skills ~/.codex/skills`).

An existing skill with the same name is moved to `~/.claude/skills-backup/` (or `~/.codex/skills-backup/`) before being replaced.

## Update

Skills are symlinked, so pulling is enough:

```sh
git -C ~/.agent-skills pull
```

Re-run `install.sh` after a pull if new skills were added, or if you installed with `--copy`.

## Add a skill

Create `skills/<name>/SKILL.md` with `name` and `description` frontmatter, commit, and push. `install.sh` picks up every directory under `skills/`.
