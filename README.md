# Kahoot! In A Nutshell — Custom Quiz Hub

A static, GitHub Pages-ready quiz hub with a dynamic quiz selection screen and automatic GitHub Actions indexing.

## How to Deploy on GitHub Pages

1. Create a new repository on GitHub and upload all files from this folder (including the hidden `.github` folder!).
2. In your GitHub repository, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. Push any commit (or run the workflow manually under the **Actions** tab) and your live site URL will appear under **Settings → Pages**.

## How to Add New Custom Quizzes

1. Create a new `.json` file inside the `quizzes/` folder (copy `quizzes/absurdist-survival-test.json` as a template).
2. Commit and push it to GitHub.
3. The GitHub Action automatically scans `quizzes/*.json`, updates `quizzes/manifest.json`, and republishes your site!
