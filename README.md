# Paper Reader

Save research papers, read and highlight PDFs, and pick up where you left off.

Paper Reader is a self-hosted reading library for researchers, engineers, and students. Each owner deploys a copy to their own Cloudflare account with a dedicated D1 database. Add a paper by URL, arXiv ID, or DOI, organize your queue with notes and read status, and export the library as JSON, CSV, or BibTeX.

[Deploy your own copy on Cloudflare Pages](#deploy-on-cloudflare-pages)

## How to use it

1. Choose **Add paper** and paste a link, arXiv ID, or DOI. Paper Reader looks up the title and authors for supported sources. You can also enter them yourself.
2. Open a paper marked **PDF** to read it in the app. The reader can highlight selectable PDF text and offers a single-column Text view when the PDF has extractable text. Other links open at the original source.
3. Return to the library to sync your PDF highlights and reading position. The reader also syncs pending changes about once a minute while open. Mark a paper read when you finish.

One deployment has one library. Open your own deployment URL on your laptop, phone, or tablet to sync your papers, highlights, and reading position through the same database. Paper Reader has no built-in sign-in. Anyone with access to your deployment can view and change its library.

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

### 1. Create your database

Clone this repository, install dependencies, and sign in to Wrangler with your own Cloudflare account. If Wrangler lists multiple accounts, select the same account for every command below.

```sh
npm ci
npx wrangler login
npx wrangler d1 create paper-reading-list --update-config=false
```

In `wrangler.jsonc`, replace `d1_databases[0].database_id` with the UUID Wrangler prints. Keep the binding name `DB` and local `preview_database_id` value `DB`. Set `name` to a Pages project name of your choice, such as `my-paper-reader`. The D1 database ID shipped in the repository belongs to the existing deployment. Your new database starts empty.

Initialize your database tables.

```sh
npx wrangler d1 migrations apply paper-reading-list --remote
```

### 2. Deploy the app

Use either Wrangler Direct Upload or the GitHub integration. Cloudflare fixes the deployment method when you create a new Pages project.

**Wrangler Direct Upload.** From the repository root, replace `my-paper-reader` with the `name` in your config. The root location lets Wrangler deploy both the static frontend and `functions/`.

```sh
npm run build
npx wrangler pages project create my-paper-reader --production-branch main
npx wrangler pages deploy dist --project-name my-paper-reader --branch main
```

Cloudflare prints your deployment URL. For updates, pull the new source while retaining your Wrangler settings, apply any new D1 migrations, then rebuild and rerun the deploy command. [Cloudflare Direct Upload guide](https://developers.cloudflare.com/pages/get-started/direct-upload/)

**GitHub integration.** Start with a fork, commit your own Wrangler settings to it, and connect the fork to Cloudflare Pages. Set the production branch to `main`, the build command to `npm run build`, and the output directory to `dist`. Use Node.js 22.13 or newer and the V2 build system or later. Disable previews or bind them to a separate database. [Cloudflare Git integration guide](https://developers.cloudflare.com/pages/configuration/git-integration/) · [Pages configuration reference](https://developers.cloudflare.com/pages/functions/wrangler-configuration/)

### 3. Verify your library

Open your new URL and confirm it starts empty. Add a public arXiv paper, highlight a passage, and return to the library so the reader can sync. Open the same URL in another browser and verify that the highlight and reading position restore.

For a private library, restrict access at the hosting layer before saving personal notes. Cloudflare Access can protect the production `pages.dev` hostname. In a signed-out browser, confirm that both the site and its `/api/papers` endpoint require access. [Cloudflare Pages Access instructions](https://developers.cloudflare.com/pages/platform/known-issues/#enable-access-on-your-pagesdev-domain)

See the [architecture](architecture.md) for the API and sync behavior and the [contributor guide](Agent.md) for where to make changes.
