---
name: fast-lean-prove
description: Write, repair, and check Lean 4 proofs efficiently. Use for formalizing a theorem, working on a Lean lemma or tactic, searching Mathlib for a related result, or checking a proof with Lake.
---

# Fast Lean Prove

Optimize for elapsed time from receiving the theorem until Lean checks the assembled proof. Include the time to join independently written lemmas. For a review, explanation, or build-only request, stay within that scope.

1. **Find the closest checked lemma.** Fix the intended statement and hypotheses. Search the project and Mathlib for a result with the same conclusion or proof structure. Give the proof author its declaration and source location, and identify what changes. Read its proof body when a particular step carries over.
2. **Keep routine calculations in one proof.** When a few algebraic steps share the same assumptions, use local `have` statements as needed. Check drafts early with the smallest target that exercises the change, using the project's pinned Lean toolchain.
3. **Decide whether a split will help.** Before tackling a hard goal, try stating a candidate helper with precise hypotheses and pointing to the exact step in the parent where its conclusion would apply. Extract it when doing so isolates a difficult argument, avoids repeated work, or lets two substantial branches proceed independently. Weigh that benefit against the work of stating, checking, and joining the helper. If the direct argument is already short or the helper merely restates the goal, keep it inline.
4. **Schedule the chosen pieces.** Follow dependencies in order. For independent lemmas worth developing separately, agree on their statements first. If parallel workers are possible, spawn them and assign those lemmas. Give each worker the relevant definitions and checked results. Check that the pieces imply the parent theorem.
5. **Revisit the decision after a failed check.** Read the remaining goal and diagnostic. Try a direct repair for a type mismatch or a missing rewrite argument. If repeated attempts leave the same mathematical fact unresolved, apply the split decision again to that subgoal. Use the mathematical obstacle as the trigger. A slow Lean run alone gives little evidence that another lemma will help. Use higher reasoning effort on the difficult step if supported, then return to the usual setting.
6. **Check the original theorem.** Build through the project's normal entry point. Check the declaration against the requested type and inspect its transitive axioms with `#print axioms`. Preserve the hypotheses and conclusion. Finish without placeholders, `sorry`, `admit`, or a new axiom that assumes a proof obligation. Report the declaration, the command that passed, and any unexpected assumptions. If the exact statement fails, explain the gap or give a counterexample.
