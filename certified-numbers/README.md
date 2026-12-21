# When a number certifies a system

A seven-page static site. **No build step, no dependencies, no external requests.**
Plain HTML and one CSS file, so it renders identically whether GitHub runs Jekyll over it
or not.

```
index.html              the arc and the finding
essay.html              "Better than what?" — motivation, construction, the identity
note.html               the short technical version
layout.html             testbed 1 — Spectral Placement Geometry
crypto.html             testbed 2 — LPN and the honest negative
interpretability.html   testbed 3 — what counts as ground truth
evidence.html           every measurement, including the failures
style.css               the only stylesheet
papers/*.pdf            five PDFs (essay, note, three papers)
```

## Deploying

**Option A — as a section of your existing site.** Copy this whole folder into
`mishrasuyash-strat.github.io` as e.g. `certified-numbers/`, commit, push. It appears at
`mishrasuyash-strat.github.io/certified-numbers/`. Nothing else to change — no Gemfile
entry, no `_config.yml` edit, no layout.

**Option B — as its own repository.** Create a repo, drop these files at the root, then
Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`.

Either way it is live in about a minute.

## Why it is built this way

- **Jekyll-safe.** No YAML front matter, so Jekyll copies every file verbatim rather than
  processing it. No `{%` or `{{` anywhere. No underscore-prefixed files or directories,
  which Jekyll would otherwise exclude from the build.
- **Relative links only.** Works at a domain root or in any subfolder, unchanged.
- **Zero third-party requests.** System font stacks instead of Google Fonts — so nothing
  to block, nothing to slow the first paint, and no third-party request from an EU
  visitor's browser.
- **Verified.** 87 internal links resolve; every page crawled with Playwright at 1280px
  and 390px; no console errors, no JavaScript, no horizontal overflow; all five PDFs
  return 200.

## Editing

`build_site.py` (one directory up from the published files, in the archive) generates all
seven pages from one template. Edit the content strings there and re-run it rather than
hand-editing seven files and letting the navigation drift out of sync.
