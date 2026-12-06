# Changelog

## 0.2.0

Deploy Paper Reader to your own Cloudflare account with a dedicated D1 database. Open the same deployment on your laptop, phone, or tablet to sync your papers, PDF highlights, and reading position.

## What's changed since 0.1.2

- Added a self-hosting guide for creating a D1 database, applying migrations, and deploying with Wrangler or GitHub integration.
- Added an in-app About dialog and a notice in the Add paper form that explains who can access saved papers and notes.
- Updated the app and installation descriptions to reflect the built-in PDF reader and cross-device reading progress.
- Updated Wrangler to 4.171.0 and documented the Node.js 22.13 minimum for the 22.x line.

Paper Reader uses one shared library per deployment. For a private library, restrict access to both the site and its API before saving personal notes.

[Deploy your own copy](https://github.com/GhOsT00712/paper-reader/blob/e59f82c010daa1178e4369ec89177f1b1baf3ee4/README.md#deploy-on-cloudflare-pages)
