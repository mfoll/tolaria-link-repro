# Tolaria Link Repro

Minimal repro for a Tolaria wikilink resolution issue with duplicate non-Markdown filenames.

## Structure

```text
tolaria-link-repro/
  a/
    note.md
    target.md
    file.yml
    document.pdf
  b/
    note.md
    target.md
    file.yml
    document.pdf
```

Both folders contain files with the same basenames:

- `target.md`
- `file.yml`
- `document.pdf`

## Repro Steps

1. Open this folder as a Tolaria vault.
2. Open `b/note.md`.
3. Click the links under `Same-folder links`.

## Expected

The links in `b/note.md` should open files under `b/`:

- `[[b/file.yml|b/file.yml]]` should open `b/file.yml`
- `[[b/document.pdf|b/document.pdf]]` should open `b/document.pdf`
- `[[b/target|b/target.md]]` should open `b/target.md`

## Actual

In the observed bug, the non-Markdown links from `b/note.md` open the same-named files from `a/`:

- `[[b/file.yml|b/file.yml]]` opens `a/file.yml`
- `[[b/document.pdf|b/document.pdf]]` opens `a/document.pdf`

The Markdown wikilink works correctly:

- `[[b/target|b/target.md]]` opens `b/target.md`

This suggests Tolaria's non-Markdown file wikilink resolver may be falling back to duplicate basenames instead of respecting the full vault-relative target path.
