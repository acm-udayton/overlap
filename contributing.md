# Contributing to Overlap

Overlap is a place to learn by building something useful for UD ACM students. If you're new to React, Spring Boot, or open source, you're welcome to contribute.

## Using AI

**You are fully responsible for all code you commit**, whether you wrote it by hand, generated it with an AI agent, or used both approaches. Reviewers will give all code the same level of scrutiny and hold you to the same standards for correctness, security, readability, and testing.

**AI tools are welcome. Try to learn something from what they suggest.** You can ask for a hint, get help understanding a stack trace, generate a first draft, or ask for a code review. You decide what goes into your pull request.

Before you submit a change, see if you can explain in your own words what it does, why it works, and how you checked it. If a part still feels confusing, try stepping through it with a small example or ask a contributor to walk through it with you. If you can't explain, justify, and defend the code, it's not ready for human code review or integration with the rest of the application.

## Protect student privacy

Use made-up student records and synthetic transcripts for development and testing. Keep real transcripts, student identifiers, and credentials out of AI prompts, file uploads, commits, screenshots, issues, and pull requests.

## Git Branching Strategy

Use GitHub flow with short-lived feature branches off of `main` for isolated development before being subjected to a pull request review by at least one other developer prior to being accepted and merged into `main`. Use merge commits, not rebasing to bring feature branches into `main`.

Adhere to the following branch naming convention:

`<prefix>/<id>-<name>`

Where the following:

- `<prefix>` is `docs`, `bug`, `feature`, or `task`.
- `<id>` is the card ID number, when available, for the work implemented by the branch. If no card is available, omit the `<id>-` and just use `<prefix>/<name>`.
- `<name>` is the text description of the branch. Try to keep branch names short (3-6 words ideally) but descriptive and unique.