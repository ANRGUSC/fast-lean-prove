---
name: fast-lean-prove
description: Write, repair, and check Lean 4 proofs efficiently. Use for formalizing a theorem, working on a Lean lemma or tactic, searching Mathlib for a related result, or checking a proof with Lake.
---

# Fast Lean Prove

Optimize for elapsed time from receiving the theorem until Lean checks the assembled proof. Include the time to join independently written lemmas. For a review, explanation, or build-only request, stay within that scope.

1. **Find the closest checked lemma.** Fix the intended statement and hypotheses. Search the project and Mathlib for a result with the same conclusion or proof structure. Give the proof author its declaration and source location, and identify what changes. Read its proof body when a particular step carries over.
2. **Keep routine calculations in one proof.** When a few algebraic steps share the same assumptions, use local `have` statements as needed. Check drafts early with the smallest target that exercises the change, using the project's pinned Lean toolchain.
3. **Split at a mathematical fact.** State the missing fact with precise hypotheses and identify where its conclusion will be used. Follow dependencies in order. If parallel workers are possible, spawn them and assign independent lemmas with agreed statements. Give each worker the relevant definitions and checked lemmas. Assemble and check their results together.
4. **Use the diagnostic to choose the repair.** Inspect the remaining goal. An explicit type or rewrite argument can resolve a local mismatch. When multiple attempts expose the same mathematical gap, isolate that step. Use higher reasoning effort on it if the host supports it, then return to the usual setting.
5. **Check the original theorem.** Build through the project's normal entry point. Check the declaration against the requested type and inspect its transitive axioms with `#print axioms`. Preserve the hypotheses and conclusion. Finish without placeholders, `sorry`, `admit`, or a new axiom that assumes a proof obligation. Report the declaration, the command that passed, and any unexpected assumptions. If the exact statement fails, explain the gap or give a counterexample.
