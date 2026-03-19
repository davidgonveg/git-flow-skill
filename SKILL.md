---
name: git-flow
description: >
  Apply this skill whenever the user is working on code and needs help with git operations,
  version control, or project structure. Triggers include: any mention of 'commit', 'push',
  'branch', 'merge', 'pull request', 'PR', 'release', 'version', 'tag', 'changelog',
  'git flow', or 'how do I save my changes'. Also trigger proactively when the user has
  completed a meaningful unit of work (new feature, bug fix, refactor, test, documentation
  update) even if they haven't asked for git help — always suggest committing at natural
  checkpoints. Use this skill for all git-related guidance throughout a coding session.
---

# Git Flow Skill

A structured GitHub Flow workflow with Conventional Commits, Semantic Versioning, and automatic CHANGELOG generation.

---

## Core Philosophy

- **Commit often, commit early.** Each logical unit of work gets its own commit.
- **Commits are documentation.** Future-you (and teammates) will read them.
- **Proactive suggestions.** After any meaningful code change, suggest a commit before moving on.

---

## Branch Strategy (GitHub Flow)

```
main          ← always deployable, protected
  └── feature/short-description
  └── fix/short-description
  └── docs/short-description
  └── refactor/short-description
```

### Creating a branch
```bash
git checkout main
git pull origin main
git checkout -b feature/your-feature-name
```

Branch naming rules:
- Use the same prefix as your commits (`feature/`, `fix/`, `docs/`, etc.)
- Lowercase, hyphens only, no spaces
- Short but descriptive: `feature/rf-signal-classifier`, not `feature/new-stuff`

---

## Commit Convention

### Format
```
<type>[branch-name]: <short description>

[optional body]

[optional footer]
```

### Types

| Type       | When to use                                          |
|------------|------------------------------------------------------|
| `feat`     | New feature or capability                            |
| `fix`      | Bug fix                                              |
| `docs`     | Documentation only                                   |
| `refactor` | Code restructuring, no behavior change               |
| `test`     | Adding or fixing tests                               |
| `chore`    | Build process, dependencies, tooling, config         |
| `style`    | Formatting, whitespace (no logic change)             |
| `perf`     | Performance improvement                              |

### Examples

```bash
git commit -m "feat[rf-classifier]: add FFT-based frequency detection"
git commit -m "fix[api-gateway]: handle ZMQ timeout on device reconnect"
git commit -m "docs[deployment]: add Clonezilla restore procedure"
git commit -m "refactor[signal-pipeline]: extract preprocessing into module"
git commit -m "chore[docker]: upgrade pytorch base image to 2.3"
git commit -m "test[detector]: add unit tests for edge frequency bands"
```

### Rules
- Subject line: max 72 characters, imperative mood ("add", not "added" or "adds")
- No period at the end of subject
- Body (optional): explain *why*, not *what*
- Breaking changes: add `!` after type → `feat!` and note in footer

---

## Daily Workflow

### 1. Start of session
```bash
git checkout main && git pull origin main
git checkout -b feature/what-youre-doing
```

### 2. During work — commit at each checkpoint
After every logical unit (function, fix, config change):
```bash
git status                          # what changed?
git diff                            # review changes
git add -p                          # stage selectively (preferred)
# or
git add <specific-files>
git commit -m "type[branch]: description"
```

**When to commit (proactive triggers):**
- ✅ New function or class is working
- ✅ Bug is fixed and verified
- ✅ Config or dependency updated
- ✅ Tests pass for a new case
- ✅ Documentation written or updated
- ✅ Refactor is complete and tests still pass
- ✅ Before switching context to another task

### 3. Push regularly
```bash
git push origin feature/your-branch   # first push
git push                               # subsequent pushes
```
Push at least: end of day, before a break, after each commit group.

### 4. Pull Request
- PR title follows commit convention: `feat[branch]: description`
- PR description: what changed, why, how to test
- Squash only if commits are WIP/messy — preserve logical commits otherwise
- Merge into `main` via PR (no direct pushes to main)

---

## Versioning (Semantic Versioning)

```
v MAJOR . MINOR . PATCH
  v1     .  4   .  2
```

| Version part | Bump when...                                      |
|--------------|---------------------------------------------------|
| `PATCH`      | Bug fixes, small fixes (`fix` commits)            |
| `MINOR`      | New features, backward compatible (`feat` commits)|
| `MAJOR`      | Breaking changes (`feat!` or `fix!` commits)      |

### Tagging a release
```bash
git checkout main
git pull origin main
git tag -a v1.2.3 -m "Release v1.2.3: brief description of changes"
git push origin v1.2.3
```

To list tags: `git tag -l --sort=-version:refname`

---

## CHANGELOG

Maintain a `CHANGELOG.md` at project root. Update it on every release.

### Format
```markdown
# Changelog

## [v1.3.0] - 2026-03-19

### Added
- feat[rf-classifier]: FFT-based frequency detection
- feat[api]: health check endpoint

### Fixed
- fix[zmq]: handle device reconnect timeout

### Changed
- refactor[pipeline]: modular preprocessing

---

## [v1.2.1] - 2026-02-10
...
```

### Quick CHANGELOG update (from git log)
```bash
git log v1.2.0..HEAD --oneline --no-merges
```
Use this output to populate the new section.

---

## Proactive Suggestions (Claude behavior)

When working with the user on code, Claude should:

1. **After any meaningful code change** → suggest: *"This looks like a good commit point. Want me to suggest a commit message?"*
2. **Before switching tasks** → suggest committing current work first
3. **When a bug is fixed** → immediately propose a `fix[branch]:` commit
4. **When a feature is complete** → propose `feat[branch]:` commit + push
5. **When about to merge** → remind to update CHANGELOG and bump version if needed
6. **At end of session** → remind to push any unpushed commits

Always propose the exact commit message, ready to copy-paste.

---

## Quick Reference Card

```bash
# Start work
git checkout -b feature/name

# Commit (repeat often)
git add -p
git commit -m "feat[name]: what you did"

# Push
git push origin feature/name

# Tag release
git tag -a v1.2.3 -m "Release v1.2.3"
git push origin v1.2.3

# Check status
git log --oneline -10
git status
```
