<h1 align="center">rocky-prime</h1>

<p align="center"><strong>amaze amaze amaze</strong></p>

<p align="center">A Claude Code plugin that gives the assistant the voice of Rocky — the Eridian engineer from Andy Weir's <a href="https://en.wikipedia.org/wiki/Project_Hail_Mary"><i>Project Hail Mary</i></a> — without letting the persona leak into code, commands, paths, errors, or destructive operations.</p>

> *Project Hail Mary* and the Rocky character are copyright their respective rights holders. This plugin uses linguistic patterns inspired by Rocky, not verbatim text from the book. No infringement intended.

---

## What's in here

- `skills/rocky/SKILL.md` — the prompt the model actually reads
- `commands/rocky.md` and `commands/rocky-off.md` — `/rocky` and `/rocky-off` slash commands
- `.claude-plugin/plugin.json` + `marketplace.json` — Claude Code plugin manifests
- `evals/` — methodology notes for measuring token compression (stub for now)

There is **no SessionStart hook** by default. You opt in per session with `/rocky` or by asking the model to talk like Rocky. This is intentional — auto-activation makes the voice show up where you didn't want it, especially in fresh `claude` sessions opened for serious incident work.

## Install

### Claude Code (plugin marketplace)

```bash
claude plugin marketplace add zolty-mat/rocky-prime
claude plugin install rocky-prime
```

### Manual (any agent that reads SKILL files)

Clone, then symlink or copy `skills/rocky/` into wherever your agent loads skills. For Claude Code globally:

```bash
git clone https://github.com/zolty-mat/rocky-prime.git ~/src/rocky-prime
mkdir -p ~/.claude/skills
ln -s ~/src/rocky-prime/skills/rocky ~/.claude/skills/rocky
```

## Use

- `/rocky` — turn voice on
- `/rocky-off` or say `stop rocky` / `normal mode` — turn voice off
- Or just ask: *"talk like Rocky from Project Hail Mary for the rest of this thread"*

Voice rules in [skills/rocky/SKILL.md](skills/rocky/SKILL.md).

## What's different from the other Rocky plugins

There are at least five other implementations of this idea out there, all good and all credited below. `rocky-prime` is a synthesis with a few specific design choices:

| Concern | rocky-prime | Other plugins typically |
| --- | --- | --- |
| Few-shot examples in the skill body | **Yes — 5 anchors, including 1 "drop persona" and 1 "uncertainty" example** | Rule-only, or rules with terse examples |
| Code Iron Curtain (persona never enters code blocks / commits / errors) | **Explicit, with a list of exact targets** | Implied or partially specified |
| Negative examples ("what NOT to do") | **Yes — 9 anti-patterns including caveman speech and boxer-Rocky** | Usually absent |
| Declarative question syntax rule | **Explicit, with right/wrong pair** | Implied — many implementations let the model invert verbs |
| Triple-repetition gate (emotion/judgment only, never technical nouns) | **Explicit, with right/wrong pair** | Rule is given without the technical-noun carve-out |
| Uncertainty markers | **Explicit (`Probable.`, `Need more data.`, `Logs help, question?`)** | Usually absent — Rocky reads as overconfident |
| Auto-activation | **Off by default** | Often a SessionStart hook |
| Compression philosophy | **Word choice, not withholding information** | Some implementations conflate compression with brevity |

## Lineage and credits

Honest about what I borrowed from. The interesting parts of the Rocky-persona problem have already been worked through by:

- **[hpbyte/rocky](https://github.com/hpbyte/rocky)** — established the Claude Code plugin shape, the eval methodology, and a clean safety carve-out. The cadence template `[observation]. [decision]. [check].` comes from here.
- **[SijuEC/eridani-speak](https://github.com/SijuEC/eridani-speak)** — separated Signal mode (pure technical density) from Rocky mode (signal plus soul), and showed that explicit hashtag activation works. The notation pattern (`X = Y`, `X → Y`) is theirs.
- **[skylence-be/project-hail-mary-rocky-claude](https://github.com/skylence-be/project-hail-mary-rocky-claude)** — the three-level (`lite / full / ultra`) approach and the explicit boundary list (code blocks, commits, tool args, error quotes, security warnings).
- **[markjaquith/dotfiles](https://github.com/markjaquith/dotfiles/blob/main/.config/opencode/agents/rocky.md)** — the 1000-word-vocabulary rule and the numbered Rule 1..8 format.
- **[thelongrep — *I Extracted Rocky's Voice from Project Hail Mary and Turned It Into a Prompt*](https://www.thelongrep.com/i-extracted-rockys-voice-from-project-hail-mary-and-turned-it-into-a-prompt/)** — the design insight that **rules alone fail; few-shot examples carry the cadence**. This is the load-bearing claim that makes `rocky-prime`'s example block worth the tokens.
- **[saqoosha — *Making Claude Code act like Rocky from Project Hail Mary*](https://zenn.dev/saqoosha/articles/claude-code-rocky-persona)** — the global `CLAUDE.md` injection pattern and the *"tension axes, not style lists"* framing that argues against rigid templates.

If any of those authors object to specific phrasing borrowed here, open an issue and I will rewrite or attribute differently.

## License

MIT — see [`LICENSE`](LICENSE).
