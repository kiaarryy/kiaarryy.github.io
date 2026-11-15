# Zhineng Jin Academic Homepage

![License](https://img.shields.io/github/license/kiaarryy/kiaarryy.github.io)
![Last Commit](https://img.shields.io/github/last-commit/kiaarryy/kiaarryy.github.io)

This repository hosts the personal academic homepage at:

https://kiaarryy.github.io

The site is a static GitHub Pages page. It keeps academic content in Markdown and configuration in YAML, so no build step is required.

## Structure

```text
.
|-- contents
|   |-- awards.md
|   |-- config.yml
|   |-- home.md
|   |-- news.md
|   |-- research.md
|   `-- publications.md
|-- static
|   |-- assets
|   |-- css
|   `-- js
`-- index.html
```

## Edit Content

- Update profile text in `contents/home.md`.
- Update publication records in `contents/publications.md`.
- Update awards in `contents/awards.md`.
- Update news in `contents/news.md`.
- Update research highlights in `contents/research.md`.
- Update site title, hero text, and labels in `contents/config.yml`.
- Replace portrait and background files in `static/assets/img/` if needed.
- Update CV content in `static/assets/Zhineng_Jin_CV.html` and export `static/assets/Zhineng_Jin_CV.pdf`.

## Preview Locally

Run a static server from the repository root:

```powershell
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Deployment

GitHub Pages serves this repository directly from the `main` branch. After committing and pushing changes, the public site may take several minutes to refresh.

## Update GitHub Contributions Locally

Use Node.js 24 and the GitHub CLI (`gh`) signed into the account whose contributions
are being published. If necessary, run `gh auth login --hostname github.com` once.
No token needs to be copied into a command or file. Existing `GH_TOKEN` or
`GITHUB_TOKEN` environment variables still take precedence for compatibility.

From the repository root, with a clean working tree:

```powershell
git pull --ff-only
node scripts/update-github-contributions.mjs
git diff --stat -- contents/github-contributions.json
```

The script queries GitHub's official GraphQL API and updates
`contents/github-contributions.json` for the previous calendar year and the current
rolling year. It only writes after both queries succeed, and keeps the existing
file and sync time when the contribution data is unchanged. The visible counts
depend on the signed-in account's permissions and contribution privacy settings.

If the snapshot changed, review and publish just that file:

```powershell
git add -- contents/github-contributions.json
git commit -m "chore: refresh GitHub contributions locally"
git push origin main
```

The contribution workflow is manual-only to avoid recurring failures while the
account is restricted. Local refresh is on demand; no Windows scheduled task is
installed. Do not put an API token in browser JavaScript.

A successful push updates the repository, but publication still depends on the
separate `pages-build-deployment` workflow. Check its result for the pushed commit
and compare `generatedAt` at
<https://kiaarryy.github.io/contents/github-contributions.json> with the local file.
If Pages is blocked, the site continues serving its previously deployed snapshot.

## License

This project is based on an MIT-licensed academic homepage template.
