# Privacy and publication guidance

The repository is meant to contain the method, not anyone's course archive. Use real notes and student work in a private AI session or a local directory outside the repository. The `.gitignore` helps prevent common accidental additions, but it is not a privacy guarantee: files already tracked by Git, pasted text, screenshots, issue bodies, and commit history still require review.

Before publishing a fork, release, ZIP, issue, or pull request, inspect every file and the full visible diff. Remove names, email addresses, student IDs, school or instructor identifiers, grades, annotations, private URLs, location data, and metadata that identifies a student or class. Replace them with fictional values only when the result is genuinely synthetic. Avoid uploading scans or substantial text from copyrighted lecture notes, homework, quizzes, or exams, even after removing names. A mathematical method can be described in original words; a handout should not be repackaged as an example.

Treat a filled course configuration, study tracker, marked answer, and chat transcript as private by default. Do not copy them into `examples/`. If you need to report a bug, write a minimal new problem that reproduces the behavior and label it as synthetic. If you use a screenshot, make one from invented content rather than redacting a real handout. Check both filenames and embedded metadata.

For a release, review the archive contents as well as the repository. If sensitive content was committed previously, deleting it from the latest version does not erase Git history or copies already downloaded; treat that as a separate remediation task. The MIT license covers only material the contributors have rights to publish.

This package was checked against the two accessible source skill ZIPs. It intentionally omits their course-specific profile, personal learning details, and all course documents. The sample course and worked question were written for this package.
