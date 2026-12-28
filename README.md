# RadO(AR)nc

A daily study tool for organ-at-risk (OAR) dose constraints in radiation oncology. One new OAR a day, followed by spaced review of the ones you have already seen.

## Put it online with GitHub Pages

1. Create a public repository, for example `RadOARnc`.
2. Upload `index.html`, `oar-data.json` and `README.md` to the top level of the repository.
3. Go to Settings, then Pages. Under "Build and deployment", choose "Deploy from a branch", then `main` and `/ (root)`, and save.
4. After a minute or two the site is at `https://YOUR-USERNAME.github.io/RadOARnc/`.

Opening `index.html` by double-clicking it does not work, because browsers block it from reading `oar-data.json`. To try it on your own computer, run `python3 -m http.server` in this folder and open `http://localhost:8000`.

## Your progress

Ratings are saved in your browser (local storage), not in this repository. Each browser and device keeps its own. The About page can copy a backup and restore it elsewhere.

## Files

- `index.html`: the whole site
- `oar-data.json`: every constraint (`entries`), the OAR cards that group them (`cards`), disease sites and landmark summaries

To correct a constraint, change it in `entries` and in the card that shows it: each card repeats the limit and hard limit in its `m` list. Keep each card's `id` the same so saved ratings still match.

## Disclaimer

Study aid only, not for treatment planning. Check each limit against the original paper, protocol or current NCCN page.

RadO(AR)nc is an independent educational project. It is not affiliated with, sponsored by or officially endorsed by NCCN or any of the authors, trial groups, journals or organizations referenced here.
