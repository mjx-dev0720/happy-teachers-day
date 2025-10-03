# Happy Teacher's Day

A tiny static page that shows a gift with an animated letter for Teacher's Day.

Files:
- `index.html` — page markup
- `styles.css` — styles and animations

How to publish this repository to GitHub

Option A — using GitHub CLI (recommended):
1. Install and authenticate `gh` (https://cli.github.com/)
2. From the project folder run:

```powershell
git init
git add .
git commit -m "Initial commit: Happy Teacher's Day page"
# create a new repository on GitHub and set remote (replace <repo-name> if you want a different name)
gh repo create "happy-teachers-day" --public --source=. --remote=origin --push
```

Option B — using Git + GitHub web:
1. Create a new repository on GitHub via the website (https://github.com/new). Do NOT initialize it with a README.
2. From the project folder run:

```powershell
git init
git add .
git commit -m "Initial commit: Happy Teacher's Day page"
# replace <your-username> and <repo-name> with your values
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

Notes
- If you'd like I can also add a tiny `LICENSE` file or convert the script into an external JS file.
- If you want me to run the commands and you grant permission to run a terminal here (and confirm you have `gh` configured), I can perform the init + push for you.
