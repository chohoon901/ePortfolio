# Sunghun Cho ePortfolio

An English-language portfolio with two project case studies and reflections from UVic Applied Data Science coursework. The static site lives in `docs/` and can run without a build step.

## Preview locally

Open `docs/index.html` in a browser. The site uses relative asset paths, so the same files work at a GitHub Pages repository URL.

## Publish on GitHub Pages

Create or select a GitHub repository. On GitHub, open **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions** once. On GitHub Free, use a public repository for Pages. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

For a new, empty repository, run these commands in the project directory and replace `<OWNER>` and `<REPOSITORY>` with the repository’s GitHub owner and name.

```powershell
git init -b main
git add .gitignore .github docs README.md
git commit -m 'Create ePortfolio site'
git remote add origin https://github.com/<OWNER>/<REPOSITORY>.git
git push -u origin main
```

If the project is already connected to a GitHub repository, commit and push the files to its default branch. The **Deploy ePortfolio to GitHub Pages** workflow publishes `docs/` whenever the default branch receives a push. Find the URL in **Settings → Pages** after the run succeeds. If Pages was enabled after the first push, open **Actions → Deploy ePortfolio to GitHub Pages** and choose **Run workflow** on the default branch.
