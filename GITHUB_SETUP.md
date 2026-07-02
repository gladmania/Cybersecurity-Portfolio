# Pushing This Portfolio to GitHub

This folder is already structured as a ready-to-go repo. Here's the fastest path to get it live:

## 1. Create a new repository on GitHub
Go to [github.com/new](https://github.com/new) and create a repo (e.g. `cybersecurity-portfolio`). **Don't** initialize it with a README — you already have one.

## 2. Fill in your details
Before pushing, open `README.md` and replace the placeholders:
- `[your.email@example.com]`
- `[LinkedIn](#)` → your actual LinkedIn URL
- `[City, State]`

Do the same in any project README if you want to add your own screenshots/diagrams later.

## 3. Push it up
This folder is **already a git repo** with an initial commit made and the branch set to `main` — you don't need to run `git init` again. Just connect it to GitHub and push:

```bash
git remote add origin https://github.com/<your-username>/cybersecurity-portfolio.git
git push -u origin main
```

If you edited the README placeholders first (step 2), commit that change before pushing:

```bash
git add .
git commit -m "Add contact details"
git push -u origin main
```

## 4. (Optional but recommended) Pin the repo
On your GitHub profile, go to **Customize your pins** and pin this repo so it's the first thing recruiters see.

## 5. (Optional) Add it to your GitHub profile README
If you have a profile README (`github.com/<your-username>/<your-username>`), link straight to this repo near the top.

## Adding visuals later
Recruiters respond well to screenshots. If you want to strengthen this further:
- Export 1–2 key screenshots per project (e.g., the Wazuh dashboard from Project 10, the threat model diagram from Project 04) and drop them in an `assets/` folder inside each project, then reference them in that project's README with `![alt text](./assets/image.png)`.
- Consider adding a short GIF/Loom walkthrough link for your favorite 1–2 projects.
