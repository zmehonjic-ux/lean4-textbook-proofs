# Textbook proofs in Lean 4

This project pairs textbook arguments with Lean 4 proofs. Each entry will identify the assumptions a textbook leaves implicit and explain how they appear in the formal statement.

## First case study · Parity

**Planned statement.** For every integer $n$, if $n$ is even, then $n^2$ is even.

| Step in the textbook argument | Question for the formalization |
| --- | --- |
| Take an arbitrary even integer. | Does the statement cover negative integers and zero? |
| Express the integer as twice another integer. | How does Mathlib encode the witness for evenness? |
| Exhibit a witness for the square. | Which equality remains after choosing the witness? |

The first proof will follow the witness construction. A second version will use a library lemma to show which part of the argument Mathlib already provides.

## Review criteria

- Cite the source by title, edition and theorem or page when adapting a textbook.
- State the domain, hypotheses and conclusion explicitly.
- Compare the Lean statement with the original claim before evaluating the proof.
- Check each proof with the project's pinned Lean toolchain. Exclude placeholders and project-specific axioms.
- Record the build command and link the checked source. Keep numerical examples separate from general proofs.

## Status

The project currently contains the formalization plan. The first Lean proof and automated build are pending.
