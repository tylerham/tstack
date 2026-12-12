---
name: leaving-pr-comments
description: Use whenever leaving comments on GitHub or GitLab (PRs, MRs, or issues).
---

# Leaving PR / MR Comments

Before posting, check the entire comment, including quoted text and
attachments, for secrets and private details.

Keep the attribution inside the note and the actual reply outside it. The
context line must start with the robot emoji. Do not add a horizontal rule,
Setext underline, heading, signature footer, or a second attribution.

Apply this format to top-level PR/MR comments, inline review/diff discussions,
replies to bots or reviewers, and written explanations used before resolving or
dismissing feedback. Do not add it to PR/MR descriptions, commit messages, or
text the user explicitly asked to post verbatim without attribution.

Write the comment itself in a direct style:

- Lead with the conclusion.
- Cite the relevant code, behavior, check, or reproduction.
- Keep it concise and avoid filler, canned thanks, or status narration.
- Distinguish verified facts from judgment.
- For inline comments, use the Markdown suggest changes format if you have a specific suggestion, for example:

  ```suggestion:-2+2

## This is an example of a change

This is some detail in this change.

```

Preview the final Markdown before posting so quoting and blank lines render as
shown. After posting, verify that GitHub or GitLab returned the comment, note,
or review URL. Resolve a review thread or discussion only after its response
was posted successfully.
