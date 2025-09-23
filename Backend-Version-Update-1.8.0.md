# 📦 Changelog 1.8.0

## ✨ New Features
- Added onboarding user preferences and tokenomics query.
- Introduced base Docker image for backend builds.
- Added Alpha query to GraphQL and restored AlphaMintService in GQL builder.
- Reports are now always deployed automatically.

## 🐛 Fixes
- Fixed deleted account username handling.
- Corrected `contentFilteringSeverityLevel` mapping in GraphQL.
- Fixed inconsistencies in response codes.
- Improved JSON decoding error handling.
- Made DB migrations idempotent and set default timezone to UTC.
- Fixed wallet deduction logic.
- **AlphaService:** removed unintended liquidity addition to alpha account; restored proper return in GQL builder.
- **Search/Tags:** fixed tag search and hashtag handling.
- **Migrations:** fixed naming issues and improved idempotency (e.g., logwins migration).

## 🧪 Tests
- Added Postman tests for onboarding preferences.
- Fixed failing integration tests after migration updates.

## ⚙️ CI/CD & Dev
- Upgraded to `actions/checkout@v5`.
- Improved workflow reliability (login retry, artifact naming).
- Reduced noise from Dependabot alerts and improved Discord reporting (token handling, JSON parsing).
- Refactored `Makefile` and updated `README`.
- Added `hot-ci` rule to `Makefile`.
- Local CI reverted back to PHP 8.3.
- Environment cleanup: use `.env.ci`, added `DB_HOST`; `.env.ci` added to `.gitignore`.
