# Paper Reader

Save research papers, read and highlight PDFs, and pick up where you left off.

Paper Reader is a browser-based reading library for researchers, engineers, and students. Add a paper by URL, arXiv ID, or DOI. Organize your reading queue with notes, tags, and read status, then export the library as JSON, CSV, or BibTeX.

## How to use it

1. Choose **Add paper** and paste a link, arXiv ID, or DOI. Paper Reader looks up the title and authors for supported sources. You can also enter them yourself.
2. Open a paper marked **PDF** to read it in the app. The reader can highlight selectable PDF text and offers a single-column Text view when the PDF has extractable text. Other links open at the original source.
3. Return to the library to sync your PDF highlights and reading position. The reader also syncs pending changes about once a minute while open. Mark a paper read when you finish.

The hosted deployment uses one shared library without accounts. Anyone with access can view and change the papers, notes, highlights, and reading progress. Use public links, and keep sensitive notes and links out of the hosted library. For your own library, run a separate instance and restrict who can access it.

PDF availability depends on the source. Some publishers block browser access, and scanned PDFs may have no selectable text. The library and reader need a network connection to fetch papers and sync state.

## Run locally

Use Node.js 22.13 or newer. From the repository root, run:

```sh
npm ci
npm run check
npm run build
npm run db:local
npm run dev
```

Open the URL Wrangler prints, typically `http://localhost:8788`. Rebuild after changing the frontend. The local D1 database is separate from production.

## Deploy on Cloudflare Pages

For your own instance, use a separate D1 database in your Cloudflare account.

1. Fork this repository and clone your fork.
2. Run `npm ci` and `npx wrangler login`, then create a database with `npx wrangler d1 create paper-reading-list`.
3. In `wrangler.jsonc`, set `name` to your Pages project name and replace the D1 `database_id` with the ID returned by Cloudflare. Keep the binding name `DB` and the local `preview_database_id` value `DB`. Commit the configuration to your fork.
4. Run `npx wrangler d1 migrations apply paper-reading-list --remote`.
5. Connect your fork to Cloudflare Pages. Set the production branch to `main`, the build command to `npm run build`, and the output directory to `dist`. Select Node.js 22.13 or newer. Use the V2 build system or later so Pages reads the D1 binding from the Wrangler configuration. Disable preview deployments or give them a separate D1 database.
6. Restrict access to the deployment before using it for private reading. Add a public arXiv paper and verify that highlighting and reading position restore from a second browser after leaving the reader.

See the [architecture](architecture.md) for the API and sync behavior and the [contributor guide](Agent.md) for where to make changes. [Cloudflare Pages configuration reference](https://developers.cloudflare.com/pages/functions/wrangler-configuration/)
