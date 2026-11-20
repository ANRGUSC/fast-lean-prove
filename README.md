# Fast Lean Prove

A portable skill for writing Lean 4 proofs. It directs a coding agent to reuse similar checked lemmas, keep routine calculations together, and assign independent proof obligations to parallel workers. The finish line is a complete theorem accepted by Lean.

## Install

For **Codex**, clone the repository into your personal skills directory.

```sh
git clone https://github.com/ANRGUSC/fast-lean-prove.git "$HOME/.agents/skills/fast-lean-prove"
```

For **Claude Code**, use its personal skills directory.

```sh
git clone https://github.com/ANRGUSC/fast-lean-prove.git "$HOME/.claude/skills/fast-lean-prove"
```

Both tools use the same [SKILL.md](SKILL.md). In a new session, ask the agent to prove a Lean theorem. To request the skill explicitly, use `$fast-lean-prove` in Codex or `/fast-lean-prove` in Claude Code. For another LLM with Lean access, paste the Markdown instructions and supply the theorem and project. [Codex skills](https://developers.openai.com/codex/skills/) · [Claude Code skills](https://code.claude.com/docs/en/skills)

## Example

> Prove `MyProject.main_bound` in this checkout. Preserve the statement, check the assembled theorem, and report the build command and axioms.

