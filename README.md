# Fast Lean Prove

A portable skill for writing Lean 4 proofs. It directs a coding agent to reuse similar checked lemmas, keep routine calculations together, split at a mathematical fact, and assign independent proof obligations to parallel workers.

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

The skill keeps the requested theorem as the final Lean declaration. A stronger helper can speed up the proof; a checked corollary then recovers the exact assumptions, boundary cases and conclusions you supplied.

> Prove `MyProject.main_bound` in this checkout. Preserve the statement, check the assembled theorem, and report the build command and axioms.

## Contributing

We welcome contributions, including AI-assisted work. See [CONTRIBUTING.md](CONTRIBUTING.md) for project-specific starting points and review guidelines.

## License

This skill and its documentation are available under the [BSD 3-Clause License](LICENSE).
