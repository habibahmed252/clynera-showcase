# Technology overview

This page shows how Clynera was built, in the order it was built, and why each part was chosen. It is high level on purpose. The source code and the technical details are private.

## Part 1: The analysis and cleaning engine

**What it does.** Reads your table, finds the problems (duplicates, missing values, mixed formats, wrong data types, inconsistent categories, outliers), proposes one fix for each, applies only what you approve, checks the result again, and produces the code and a report of what ran.

**How it decides.** A rule-based module and statistics detect the problems. An operations research decision engine chooses between candidate fixes: it compares them on your own data, shows how each one performed, and suggests the best. You can pick another. Unclear cases are left to you, and text values are never guessed.

**Why this way.** Rules and statistics are predictable, explainable and safe on valid data. Comparing candidate fixes on the user's own data avoids one-size-fits-all defaults. Keeping the human as the decision maker is the core principle of the product.

## Part 2: The AI part (in training, not live)

**What it is.** Helper machine-learning models, trained separately on real data, to support the rules in cases where rules struggle.

**Status.** In training. **Not part of the live site.** A model will be added only when it is reliably better than the rules on real data.

**Why this way.** The rules stay the base because they are transparent. Models are a helper layer, tested before they are trusted.

## Part 3: The backend

**What it does.** Handles accounts and password reset by email, and keeps ratings, feedback and aggregate usage numbers for the owner's private dashboard.

**What it does not do.** It does not receive your file. The cleaning runs in your browser, and file content is never uploaded or stored. See [privacy-and-security.md](privacy-and-security.md).

**Why this way.** A small, free, always-on backend was enough: the heavy work happens on the user's device, which protects privacy and keeps the product free to run.

## Part 4: The frontend

**What it does.** A simple, sectioned web interface: upload, review problems and fixes, tick what you want, see the result, download. Arabic and English, light and dark mode.

**Why this way.** A website, not an app, so it works from any device with nothing to install. Everything is shown and nothing is hidden, so the user can follow and control each step.

## Evaluation

Results so far are a **preliminary internal benchmark**, not a guarantee. Clynera is an early product and is still being tested and improved.
