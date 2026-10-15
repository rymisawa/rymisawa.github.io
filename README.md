# Ryo Misawa — personal website

A simple, single-page academic CV and publication list for `https://rymisawa.github.io`.
Uses only black, gray, and white, with no figures.
Built with plain HTML and CSS; no dependencies or build step.

## Preview locally

From this directory, run:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Edit

- `index.html`: affiliation, education, awards, fellowships, funding, invited talks, and publications.
- `ja.html`: Japanese version, linked from the top right of the English page.
- `styles.css`: shared colors, typography, and responsive layouts for both languages.
- `favicon.svg`: browser icon.

Education and the award are based on the supplied CV. The current Ph.D. student
affiliation and the original seven publication entries are based on the public
[researchmap profile](https://researchmap.jp/rmisawa), retrieved October 15, 2026
through its public API. Preprints are labeled explicitly. This is a static
snapshot; edit `index.html` to update the list. The M.Eng. completion in March
2026 and Ph.D. start in April 2026 were confirmed by Ryo Misawa. Funding periods
were supplied by Ryo Misawa; agency and program names were checked against their
official websites. The eighth publication, “Observation of g-wave altermagnetic
multipole,” was added from <https://arxiv.org/abs/2609.01969>.

## GitHub Pages

Publish the root of this repository with GitHub Pages. The `.nojekyll` file
allows the static files to be served directly. The repository is already named
`rymisawa.github.io`, matching the intended website address.
