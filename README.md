<p align="center">
  <img src="assets/banners/github-banner.jpg" alt="Clynera: data chaos? Under control." width="100%">
</p>

# Clynera

**Messy data goes in. It comes out clean.**

Clynera is a free web tool that cleans CSV and Excel files. It finds the problems in your table, suggests one fix for each, and applies only the fixes you tick. Your original file is never changed, and you stay the decision maker at every step.

**Website:** https://clynera.pages.dev

> This repository is a product showcase. It holds the description, screenshots and images of Clynera. The source code is private.

## Screenshots

| Home | Log in or create an account |
|---|---|
| ![Home](assets/screenshots/homepage.jpg) | ![Login](assets/screenshots/login.jpg) |

| Upload | Cleanliness score |
|---|---|
| ![Upload](assets/screenshots/upload.jpg) | ![Score](assets/screenshots/cleanliness-score.jpg) |

| Issues with suggested fixes | Result: before and after |
|---|---|
| ![Issues](assets/screenshots/issues-and-fixes.jpg) | ![Result](assets/screenshots/result-before-after.jpg) |

| Operation log, with undo per step | What changed, and the generated code |
|---|---|
| ![Log](assets/screenshots/operation-log.jpg) | ![Changes](assets/screenshots/changes-and-code.jpg) |

| FAQ | Before and after example |
|---|---|
| ![FAQ](assets/screenshots/faq.jpg) | ![Before and after](assets/screenshots/before-after-example.jpg) |

All screenshots use a made-up sample file.

## Highlights

- **You approve every step.** Only ticked fixes run. Fixes that delete data start unticked.
- **Your file stays on your device.** It is processed inside your browser and never uploaded to a server.
- **Transparent.** You get the Python code of what ran, an operation log with undo per step, and a report about your data.
- **Honest about uncertainty.** Candidate fixes are compared on your own data and the results are shown. Unclear cases are left to you.
- **Arabic and English data supported.**

## How to use it

1. Create an account with an email and a password (or log in). A forgotten password is reset with a code sent to your email.
2. Upload one CSV or Excel file.
3. Review the detected problems. Each comes with a suggested fix, confidence, risk and a preview.
4. Tick the fixes you want and run them.
5. Download the cleaned CSV or Excel, the Python code, and the report.

More detail: [docs/workflow.md](docs/workflow.md).

## Documentation

| Topic | File |
|---|---|
| Product overview | [docs/product-overview.md](docs/product-overview.md) |
| Features | [docs/features.md](docs/features.md) |
| Workflow | [docs/workflow.md](docs/workflow.md) |
| Technology overview (structure and why) | [docs/technology-overview.md](docs/technology-overview.md) |
| Privacy and security | [docs/privacy-and-security.md](docs/privacy-and-security.md) |
| FAQ | [docs/faq.md](docs/faq.md) |
| Demo | [demo/demo-video.md](demo/demo-video.md), [demo/demo-links.md](demo/demo-links.md) |
| Roadmap | [roadmap/future-plans.md](roadmap/future-plans.md) |
| Changelog | [CHANGELOG.md](CHANGELOG.md) |

## Status

Clynera is an early product that is still being tested and improved. Any accuracy figure is a preliminary internal benchmark, not a guarantee.

## Author

**Habiba Ahmed Talat**, solo founder of Clynera.
LinkedIn: https://www.linkedin.com/in/habiba-ahmed-77b45b3a7

© 2026 Habiba Ahmed Talat. All rights reserved.
