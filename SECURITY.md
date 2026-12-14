# Security Policy

## Supported Versions

Security fixes are generally made to the latest version on the `main` branch and the version currently deployed from it. Older copies or forks may not receive updates.

## Reporting a Vulnerability

Please do **not** report security vulnerabilities in a public GitHub issue, discussion, or pull request.

Instead, use GitHub's **Report a vulnerability** option on this repository's **Security** tab to send a private vulnerability report to the maintainers. If that option is unavailable, contact the repository owner privately through GitHub and ask for a secure way to share the details.

When reporting, please include:
- A clear description of the suspected vulnerability and its potential impact.
- The affected page, feature, file, or component.
- Steps to reproduce the issue, preferably using a test account and non-sensitive data.
- Any relevant screenshots, logs, or proof of concept that does not expose real users' information.

Please allow the maintainers reasonable time to investigate and prepare a fix before publicly disclosing the issue. We will make a good-faith effort to acknowledge reports and provide updates as we investigate.

## Security Notes

This project is a browser-based quiz application. Its security boundaries include the website code, Supabase authentication and database policies, and peer-to-peer multiplayer features.

- Never include passwords, access tokens, private keys, service-role keys, or other secrets in a report or public repository content.
- The Supabase publishable key used by the browser is intended to be public. Database access must still be protected by appropriate Row Level Security (RLS) policies.
- Browser-side checks, including quiz anti-cheat measures, are deterrents and must not be treated as a trusted security boundary.
- Multiplayer rooms use peer-to-peer browser connections; do not share private information in room names, chat, or quiz content.
- Do not test against other users' accounts, data, or sessions. Use accounts and data you control, and avoid actions that could disrupt the live service.

Thank you for helping keep Kahoot! In A Nutshell and its users safe.
