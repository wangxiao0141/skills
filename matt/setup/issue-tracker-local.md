# Issue tracker: Local Markdown

Work items, issues, and PRDs for this repo live as markdown files in `.scratch/`.

## Conventions

- One feature per directory: `.scratch/<feature-slug>/`
- The PRD is `.scratch/<feature-slug>/PRD.md`
- Implementation issues are `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01`
- Status is recorded as a `Status:` line near the top of each issue file (see `triage-labels.md` for the state strings)
- Comments and conversation history append to the bottom of the file under a `## Comments` heading

## When a matt skill or user asks to publish a work item

Create a new file under `.scratch/<feature-slug>/` (creating the directory if needed).

## When a matt skill or user asks to fetch the relevant ticket

Read the file at the referenced path. The user will normally pass the path or the issue number directly.
