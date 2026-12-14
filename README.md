<p align="right">
  <a href="README.md"><img src="assets/language-en-active.svg" alt="English" height="28"></a>
  <a href="README.zh-CN.md"><img src="assets/language-zh.svg" alt="简体中文" height="28"></a>
</p>

# Math Exam Review Skills

Turn your own math course materials and mistakes into a focused exam review. The primary `math-exam-review` skill maps verified coverage, diagnoses the first error in student work, and trains recognition of new problem forms. The optional `lecture-tutor` skill explains uploaded notes in their original order, one section at a time.

The repository contains reusable instructions and **fictional examples only**. It has no course handouts, exam scans, student submissions, or personal learning records. It does not automatically read files on your computer or upload documents to GitHub.

## Choose a module

| Module | Use it when | It produces |
| --- | --- | --- |
| [`math-exam-review`](skills/math-exam-review/SKILL.md) | You are preparing for an exam and have a syllabus, notes, practice material, or marked work | A source-backed review map, error diagnosis, targeted variations, and mock or short-session practice |
| [`lecture-tutor`](skills/lecture-tutor/SKILL.md) | You want to understand a particular lecture page or derivation | A section-by-section explanation using the source's order and notation |

Install just the review module if that is your main need. Install tutor separately if you also want lecture walkthroughs. They share source fidelity and notation rules, but the review module decides **what to practice next** from exam evidence; tutor decides **what to explain next** from the lecture's sequence. There is no required dependency between them.

## Install and use

In a Codex-style skills environment, copy either `skills/math-exam-review/` or `skills/lecture-tutor/` into your skills directory, keeping each `SKILL.md` in its own folder. Other AI tools may support skill folders differently; when they do not, provide the relevant `SKILL.md` as instructions in your private session. Review is the primary entry point.

Then provide your own materials **privately to the AI tool**, not to this repository. Useful inputs are an explicit exam-scope statement, the relevant lecture pages, assigned or practice questions, your attempted solutions, and any feedback. You can also supply a local course configuration based on [`examples/course-config.example.yaml`](examples/course-config.example.yaml). The config is optional; it is a preference and evidence index, not a replacement for the actual notes. Do not commit a filled-in config that includes private data.

For example, ask: “Use math-exam-review to map my exam scope from these notes and quiz corrections. Show what is confirmed, what is inferred, and the three highest-priority gaps. Keep my practice paper unused until I ask for a mock exam.” Or ask: “Check my solution line by line, find the first error, then give me a new variation with a full answer.” The fully fictional [sample session](examples/sample-review.md) shows the intended behavior.

For lecture walkthroughs, ask: “Use lecture-tutor on page 4. Follow the lecturer's notation, explain the derivation, and stop after this section.” If the tutor skill is not installed, the review skill can still explain a local step in a problem; it simply does not run a sustained note-by-note teaching sequence.

## Design and limits

The skills distinguish source facts, inferences, and newly written practice problems. They preserve valid course methods and notation, identify uncertainty in unreadable work, and check mathematics before calling a line wrong. They never guarantee that a topic will appear on an exam. The AI tool must have access to the relevant file or page to make a source-specific claim.

These modules were generalized from two accessible personal prototypes, one for exam review and one for lecture tutoring. The original course-specific map, personal notation rules, and course examples are deliberately excluded from this public package. The optional tutor remains separate because its page-by-page teaching flow would otherwise crowd the review skill's exam decisions.

See [privacy and publication guidance](docs/PRIVACY.md) before using real course material in a fork, example, issue, or pull request.

## License

The original instructions and synthetic examples in this repository are available under the [MIT License](LICENSE). This license does **not** grant rights to third-party lecture notes, assignments, or exam papers that a user supplies privately.
