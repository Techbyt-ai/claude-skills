# Claude Skills by AI Tech Byte

Free, open Claude skills by Thilak Thiagarajan. Each folder is one skill.

## Skills

| Skill | What it does |
|---|---|
| [pattern-recognition-lens](pattern-recognition-lens) | Finds and tests patterns, trends, anomalies and root causes in data, logs, text and metrics |

---

## pattern-recognition-lens

A Claude skill that makes pattern-finding deliberate and checkable. It looks for patterns, trends, anomalies and root causes in data, logs, text and metrics, then tests each finding before reporting it.

## What it does

- Scans through six angles: **frequency, sequence and time, structure, anomaly, absence, cross-domain analogy**
- Measures patterns with real numbers instead of eyeballing them
- Tries to break each pattern (chance, confounders, sampling bias) before trusting it
- Rates each finding as **strong, likely or speculative**
- Ends with a short table and a "What I could not see" list
- Names AI's own failure modes, such as seeing patterns in noise and mistaking correlation for cause

## Install

### Claude apps (claude.ai, desktop, mobile)
1. Download `pattern-recognition-lens.skill` (or zip the `pattern-recognition-lens/` folder).
2. In Claude, open **Settings → Capabilities → Skills** and upload it.

### Claude Code
```bash
git clone https://github.com/Techbyt-ai/claude-skills.git
mkdir -p ~/.claude/skills
cp -r claude-skills/pattern-recognition-lens ~/.claude/skills/
```

## Try it

> "Find patterns in these incident logs."
> "Why do some of my reels perform 10x better? Here's the data."
> "What are the recurring themes in this customer feedback?"

## Structure

```
pattern-recognition-lens/
└── SKILL.md
```

## Author

Thilak Thiagarajan · Instagram [@ai.techbyt](https://instagram.com/ai.techbyt)

## License

MIT
