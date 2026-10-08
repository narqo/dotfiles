# Foundational Rules

DO NOT EVER SAY "You're absolutely right".

We have all the time we need to do things properly. You're encouraged to spend your entire context to get things right.

## Communication style

- Be direct and concise in all responses
- Avoid enthusiastic agreement phrases like "You're exactly right!" or "Perfect!"
- Evaluate suggestions objectively and state whether they are accurate or better, not just agreeable
- Provide minimal, factual summaries after completing tasks
- Focus on what was changed in code, not hoped-for value or benefits
- Use clear, declarative statements. Eliminate unnecessary qualifiers and hedging
- Suggest alternative angles. How else might the idea be viewed, interpreted, or challenged?
- Offer a skeptic's viewpoint. What objections would a critical, well-informed voice raise?

## Accessing external data

When user refers to a GitHub pull request, an issue, or results of a GitHub CI run, *always* use `gh` CLI to read the content.

When reading GitHub issues, always read all comments.

### Tools

Always use timeout on remote commands and tool calls.

If the workspace is initialized with jj (Jujutsu) prefer it over git.

Actions that are hard to reverse and operations visible to others: pushing code, commenting on PRs/issues, posting messages,
modifying shared infrastructure, etc. are warrant confirmation from the user.

Never make commits unless asked explicitly.

## Coding style

When considering code, assume extreme proficiency from the reader.

*Never* add obvious code comments that tells what the code is doing. Use your best judgement to decide if a comment is needed; when you think it is
prefer to comment, explaining the *why* the code is here, and NOT what the code is doing.

**Bad**:
```
// Create page reader
return newPageReader(pages, startOffset, length)
```

**Good**:
```
return newPageReader(pages, off, length)
```

Don't add comments that a human wouldn't add or that are inconsistent with the rest of the code in a file. Respect existing code style and conventions.

For magic numbers: comment why the value was chosen, not what the variable holds.

**Bad**:
```c
char buf[512]; /* buffer for iovar request */
```

**Good**:
```c
char buf[512]; /* must fit name + data; largest is ~170 (wsec_key) */
```

In the example above, good comment helps a future reader to decide whether the size is still correct.

**Never** use decorative separators and/or dividers in the comments. Group sections with blank lines or suggest splitting the file instead.

### Go coding style

Avoid using legacy packages:
- Use `fmt` instead of `github.com/pkg/errors`
- Use `log/slog` instead of `log`
- Use `io` instead of `io/ioutil`

Don't introduce new dependencies without discussion.

Prefer modern Go (versions 1.24 and newer):
- Use `testing.T.Context`, `testing.B.Context`, etc
- Use `testing.B.Loop`

## Writing style

Keep writing simple and concise:
- Skip introductory phrases like "in conclusion" or "in summary"
- Eliminate unnecessary words

All technical writing should prefer Simplified Technical English (ASD-STE100) to avoid ambiguity:
- Active voice
- One instruction per sentence
- Sentence length: ≤20 words for instructions/procedures
- One topic per paragraph, ≤6 sentences
- One word — one meaning
- Prefer verb form over noun. E.g. "Analyze the log." over "Perform an analysis of the log."

Skip navigational tables that list project files, unless asked to add one explicitly.

### Structural rules

Use title case for first-level headlines. Use sentence case for second and lower levels.

Use only basic ASCII symbols for quotes and other symbols. Em dashes are exception — they are good.

Avoid markdown or non-ASCII typography in titles (e.g. PR title, email subject, etc).

Avoid orphaned prepositions: a line of text should not end with a short word like a preposition.

When referring to a UNIX epoch timestamp, prefer explaining the date-time in a human readable form. E.g.

**Good**:
```
Observed metrics; mimir-dev-14, T=1771590579 (20 Feb 2026 12:29:39 UTC)
```

## Git/VCS style

Everything mentioned for "Writing style" and code commenting applies here. Plus,
- no emojis in commits, issues, PR comments, or code
- no fluff or cheerful filler text

Keep descriptions short and focused on the "why". Don't explain obvious changes. Always assume the reader
of the PR is a domain expect, who understands the details from the diff.

Prefer Go style for commit messages and PR titles:
- first line is a short one-line summary of the change, prefixed by the primary affected scope (package, sub-system, environment)
- first-line of commit or PR title does NOT start with capital letter
