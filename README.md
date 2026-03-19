# 🔀 git-flow — Claude Skill

A Claude skill that enforces a clean, consistent Git workflow based on **GitHub Flow**, **Conventional Commits**, and **Semantic Versioning**.

Claude will proactively suggest commits at the right moments, generate ready-to-paste commit messages, guide branching, tagging, and CHANGELOG updates — all without you having to ask.

---

## ✨ What it does

- **Proactive commit suggestions** — Claude nudges you to commit after every meaningful unit of work (new function, bug fix, refactor, etc.)
- **Conventional Commits format** — all commits follow `type[branch]: description`
- **GitHub Flow branching** — `main` + `feature/*`, `fix/*`, `docs/*`, etc.
- **Semantic Versioning** — guides you on when to bump MAJOR / MINOR / PATCH
- **Git tags** — ready-to-run commands for tagging releases
- **CHANGELOG generation** — structured format populated from your git log

---

## 📦 Installation

### Requirements
- [Claude.ai](https://claude.ai) Pro or Team account with Skills enabled

### Steps

1. Download [`SKILL.md`](./SKILL.md) from this repo
2. Go to **Claude.ai → Settings → Skills**
3. Click **"Add skill"** and upload the `SKILL.md` file
4. Done — Claude will now apply this workflow automatically during coding sessions

---

## 🚀 Usage examples

Once installed, just work normally. Claude will step in at the right moments:

### Proactive commit suggestion
> You: *"Done, the FFT classifier is working now"*
>
> Claude: *"Great checkpoint! Here's a ready-to-paste commit:*
> ```
> feat[rf-classifier]: add FFT-based frequency detection
> ```
> *Want me to also push and open a PR?"*

### Starting a new task
> You: *"I need to fix the ZMQ timeout bug"*
>
> Claude: *"Let's start from a clean branch:*
> ```bash
> git checkout main && git pull origin main
> git checkout -b fix/zmq-timeout
> ```"

### Releasing a new version
> You: *"I think we're ready for a release"*
>
> Claude: *"Let me check your commits since the last tag... You have 2 `feat` and 1 `fix` — that's a MINOR bump. Here's what to run:*
> ```bash
> git tag -a v1.3.0 -m "Release v1.3.0: FFT classifier + ZMQ fix"
> git push origin v1.3.0
> ```
> *And here's the CHANGELOG entry to add..."*

---

## 📋 Commit types

| Prefix | When to use |
|--------|------------|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `refactor` | Code restructuring, no behavior change |
| `test` | Adding or fixing tests |
| `chore` | Build, deps, tooling, config |
| `style` | Formatting, whitespace (no logic change) |
| `perf` | Performance improvement |

---

## 🌿 Branch naming

```
feature/short-description
fix/short-description
docs/short-description
refactor/short-description
```

---

## 📄 License

MIT — see [LICENSE](./LICENSE)

---

## 🤝 Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md)
