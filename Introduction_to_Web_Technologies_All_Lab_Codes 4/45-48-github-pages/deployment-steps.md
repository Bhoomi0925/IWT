# Deploy a static website with GitHub Pages

1. Create/sign in to a GitHub account and create a new repository, for example `my-college-site`.
2. Put the website's `index.html`, CSS, images and other assets in the repository.
3. In the project folder, run:

```bash
git init
git add .
git commit -m "Create college website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/my-college-site.git
git push -u origin main
```

4. On GitHub, open the repository → Settings → Pages.
5. Under Build and deployment, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait for deployment and open the Pages URL shown in Settings → Pages.
8. Ensure the homepage is named exactly `index.html`. Use relative paths such as `css/style.css`.
9. To update: edit files, then run `git add .`, `git commit -m "Update website"` and `git push`.
