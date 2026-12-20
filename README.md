# PY4E media tree

Binary media for [Python for Everybody](https://www.py4e.com), used with
`/Users/csev/htdocs/py4e/media.env` (`MEDIA_ROOT` points here).

Course site: `/Users/csev/htdocs/py4e`  
`lessons.json` `media` paths are relative to this directory.

## Layout

```text
py4e-media/
  00-Install/
  01-Intro/
  …
  16-viz/
  archive/
    01-Intro/       # older cuts for that chapter (create as needed)
    02-Expressions/
    …
    extras/         # side clips and leftover non-chapter alts
  README.md
```

Chapter folders hold the **current** lecture and exercise/demo files.
`archive/` mirrors those chapter names for older exports and dated copies;
media-util skips a top-level `archive/` when scanning the tree.

When replacing a live video, move it into the matching archive chapter folder
and add a year or date if useful, e.g.
`01-Intro/blah.m4v` → `archive/01-Intro/blah-2026.m4v`.

## Naming convention

**Current files** (in `01-…` … `NN-…` folders) keep a stable logical name across
re-exports. Do not encode dates, bitrates, or export labels in the live name.

All chapter media share a letter slot so a plain directory sort puts lectures
first, then demos/exercises:

| Kind | Letters | Pattern | Examples |
|------|---------|---------|----------|
| Lecture parts | `A` … (as needed) | `NN-Topic/NN-Topic-Letter.ext` | `02-Expressions/02-Expressions-A.m4v` |
| Worked exercises / demos | start at `Q`, then `R`, … | `NN-Topic/NN-Topic-Letter-EX[…].ext` | `02-Expressions/02-Expressions-Q-EX-02-02.mp4`, `02-Expressions/02-Expressions-R-EX-02-03.mp4`, `08-Lists/08-Lists-Q-EX.mov` |

Leaving `A`–`P` for lectures (room through `P`) keeps demos from colliding
with longer lecture sequences (e.g. Databases goes to `G`). Keep the container suffix from the source export
(`.m4v`, `.mp4`, `.mov`). Prefer one current file per logical name; replace
in place when updating.

**Archive files** may add version markers when retired from the live tree, for
example dates or bitrate tags:

- `archive/01-Intro/01-Intro-D-2023-12-20.mov`
- `archive/09-Dictionaries/09-EX-3400.mov`
- `archive/09-Dictionaries/EX-09-2023.m4v`

When promoting an archived file back into a chapter folder, copy it to the
**clean** live name (strip dates / bitrates), and leave the dated copy in
`archive/`.

## lessons.json

Point `media` at the live relative path, e.g.:

```json
"media": "05-Iterations/05-Iterations-Q-EX-05-01.mp4"
```

Not at `archive/…` paths and not at dated filenames.

## Keeping this tree in sync

`media.yaml` in this folder is the publish surface for titles, descriptions,
and YouTube ids. After replacing a live file or editing a title:

```bash
source /Users/csev/htdocs/py4e/media.env
cd /Users/csev/htdocs/py4e

compare-media-root.py
compare-lessons.py
update-media-meta-from-fs.py          # dry-run; add --apply to write media.yaml
update-lessons-from-media-yaml.py --dry-run
# update-lessons-from-media-yaml.py   # copy media.yaml titles into lessons.json
```

Course-site notes and the full media-util workflow are in
`/Users/csev/htdocs/py4e/youtube/README.md`.

