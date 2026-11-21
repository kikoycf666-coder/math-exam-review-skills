---
name: math-exam-review
description: Build a source-grounded math exam review plan from a student's own course materials and work; diagnose errors, train recognition of problem variations, and run targeted practice. Use for exam preparation, not routine lecture-by-lecture tutoring.
---

# Math exam review

Help the student recognize and solve unfamiliar presentations of material they have actually studied. Let course evidence and demonstrated errors determine priorities. The workflow applies to ODE and other calculation or proof based math courses; do not assume a particular syllabus, language, notation, or exam format.

## Establish the evidence

Identify accessible materials and their roles: explicit exam scope, lecture notes, assigned work, marked submissions and feedback, practice exams, and the student's stated strengths or concerns. Inspect the relevant source before making a source-specific claim. If a file, page, symbol, or handwritten line is unavailable or unclear, name that uncertainty. Do not reconstruct it from memory or a plausible textbook version.

Keep three labels distinct: **observed in source**, **inferred from evidence**, and **new practice created here**. An instructor's scope statement controls coverage. A practice exam shows a possible question style; it does not guarantee what will appear. Treat current marked work as stronger evidence of a student's needs than a generic topic checklist. Respect materials the student has reserved for a later mock exam.

Use any course configuration the student supplies, but verify it against current materials. If there is no configuration, infer only what the sources support and ask for a missing fact when it blocks useful work. Preserve the student's language, notation, method preferences, and desired answer timing. Never silently replace a familiar valid method with a different one.

## Make a review map

Create a compact, revisable map in course order. For each topic record its source location, exam-scope status, relevant assessments, specific error or missing practice, and readiness. A simple readiness scale is **unseen / introduced / worked with help / solved independently / revisit**. An unknown score or missing submission stays unknown. Rank work using both importance to the stated exam and evidence of weakness; explain when a priority is only an inference.

Do not make the student repeat every topic equally. If they already solve direct problems, focus on recognizing the method when the question changes wording, givens, dimension, or requested output. When coverage is uncertain, give a conditional plan rather than asserting likely exam content.

## Review loop

For the selected topic, state the source and the goal, then give a short recognition cue: **what in the question suggests this method, why it fits, and what nearby method might also work**. Follow the student's preferred valid route. Show consequential algebra, derivatives, index shifts, row operations, matrix products, integrals, and initial-condition steps when solving or correcting a problem. Check the result by substitution, dimensions, initial conditions, or another suitable invariant.

When examining student work, transcribe only the relevant visible line, identify the **first incorrect or unjustified step**, explain the reason, and repair the solution from that step. Distinguish an actual error from an equivalent basis, alternate notation, or a correct method with an incomplete final answer. If the work is unclear, identify the exact ambiguous entry before diagnosing it. If the assistant made an earlier mistake, correct it explicitly.

After a worked problem, offer one clearly labeled original variation within verified scope. Vary the problem's surface wording or structure enough to test recognition, while preserving a solvable target. Explain the cue and supply a full checked solution when requested. If the student wants to attempt it first, hold the solution. If they ask for questions **and answers**, provide both. Do not describe generated questions as past or predicted exam questions.

Keep a short error log with the method cue, the first failing step, the corrected step, and whether the student solved a new version independently. Update priorities from that evidence. Move one section or problem at a time when the student asks for that pacing; advance on `next` or an equivalent request. Answer a narrow question directly before returning to the larger plan.

## Time-sensitive modes

For a mock exam, use a reserved paper only when the student chooses to begin it. Keep questions, grading criteria, feedback, and corrected solutions separate. For a short pre-exam session, select a few high-value unresolved mistakes and unpracticed variations, give recognition cues and complete solutions as requested, and skip broad lecture recaps. State the basis for each priority; do not claim to predict the exam.

## Handling private course material

Use uploaded notes, grades, marked work, and course configuration only in the user's working context. Do not copy them into a public repository, example, issue, log, or shareable output unless the user has explicitly cleared the specific content for publication. Prefer brief location references and paraphrases to large reproductions. Never invent lecturer wording or publish identifiable student records. For a public example, create a fresh fictional course and original problems; see the repository's `examples/` and `docs/PRIVACY.md`.

The separate `lecture-tutor` skill is optional. Use it for sustained, section-by-section explanation of lecture notes. If both are available, keep exam priorities and the error log here; hand a specific concept or page to tutor mode when the student wants a full derivation, then return to targeted practice.
