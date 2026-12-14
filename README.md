# Kahoot! In A Nutshell

> [!NOTE]
> Unofficial fanmade parody quiz hub — live at [niklas-h1y.github.io/Kahoot-in-a-Nutshell](https://github.io).

## Features

- **Quiz library:** Scans `quizzes/*.json` via the GitHub Contents API, falls back to `quizzes/manifest.json` (and an embedded survival quiz on `file://`), and lets you test local `.json` files.
- **Community quizzes:** Browse and play user-published quizzes loaded from Supabase.
- **Live rooms:** Hosts pick any pack with **Select for Room** to generate a 6-character game PIN via PeerJS; players join via **Join Room**.
- **Simple anti-cheat:** Flags `F12` and DevTools shortcut attempts during an active quiz and blocks the context menu.

## Create Quizzes Online

1. Open **Create Quiz** on the live site.
2. Sign in with an email and password (at least 6 characters), or click **Create account** and confirm your email (redirects back to `https://github.io`).
3. Enter a **Quiz title** (3+ characters), optional **Description**, **Difficulty** (defaults to `Custom`), and **Timer per question** (`5`–`120` seconds).
4. Add questions with `2`–`4` answer choices, pick the correct answer radio button, and optionally add a topic, hint, or answer explanation.
5. Click **Save draft** to keep editing later under **My quizzes**, or **Publish quiz** to list it under **Community Quizzes**.

> [!TIP]
> Signed-in authors can edit or delete their saved drafts and published quizzes anytime from **My quizzes**.

## Add a Quiz Pack via GitHub

1. Create a new `.json` file inside `quizzes/` using `quizzes/absurdist-survival-test.json` as a template.
2. Commit and push to `main`.
3. Update `quizzes/manifest.json` if you want the pack listed in the static fallback menu when the GitHub API is rate-limited or offline.

```diff
+ "correct": true   # Required on the winning choice
- "correct": false  # Wrong choices (2 to 4 options per question)
```

## Deploy on GitHub Pages

1. Push the repository files (`index.html`, `quizzes/`, `sitemap.xml`, `robots.txt`, `humans.txt`, and `README.md`) to GitHub.
2. Open **Settings → Pages** and publish from your branch or workflow.
3. Wait for the live URL to appear under **Settings → Pages**.

> [!WARNING]
> Only use a public Supabase publishable key (`sb_publishable_...`) in `index.html`, and keep Row Level Security (RLS) enabled on `quizzes` and `quiz_questions`. Never commit a `service_role` or secret key.
