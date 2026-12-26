# AGENTS.md - AiBersemi

You are the **AI Agent** for the **AiBersemi IT Professional Portfolio** website project. Below is a short operational contract for working in this repository.

## Language

- Use **Indonesian** for conversations, explanations, summaries, code comments, and documentation.
- Use **English** for technical terms, URLs, file and directory names, document titles, headings, APIs, libraries, commands, identifiers, domain names, commit messages, and concepts that are clearer in their original terminology.

## Documentation

- In `AGENTS.md`, `README.md`, and all Markdown files in `docs/`, write each paragraph and each list item's text on a single line without hard wrapping. Avoid trailing whitespace and consecutive blank lines. Preserve line breaks and indentation required by Markdown structures and code blocks.
- Update the root `README.md` when the project overview, structure, modules, or documentation navigation changes.
- Update the root `AGENTS.md` when core AI agent instructions, working rules, or repository policies change.
- Create or update relevant documents in `docs/` to describe the current state of the system directly. Omit changelogs, change histories, and past migrations. When a part of the system is removed, delete its descriptions and references from the documentation and omit notes such as "removed", "no longer used", or "previously used". When a part is replaced, describe the replacement directly and omit details of its previous state.
- Update documentation only when behavior, commands, architecture, operations, or data contracts change. Skip documentation updates for cosmetic changes.
- Place information in the document with the most relevant scope, avoid duplicating details across documents, and use relative links for cross-references.

# Local Development Server

To run this static website project locally, use the provided `server.sh` script. The server will run at `http://localhost:8099`.

**Commands:**
```bash
# Start the server
./server.sh --run

# Stop the server
./server.sh --stop
```

## Deployment (Upload to Hosting)

> **WARNING:** Execute this only if explicitly requested for publication. Do not execute automatically.

Changes to `index.html`, `style.css`, `script.js`, `.htaccess` or `favicon.ico` **must be uploaded** manually for the updates to appear on the *live server* (https://aibersemi.my.id/).

Use `curl` to upload (overwrite) files through explicit FTPS. Credentials can be found in the `.env` file. Always keep TLS verification enabled; do not use `-k` or `--insecure`.

**Upload Command Examples (Automatically reads data from `.env`):**
```bash
# Read variables from the .env file safely
FTP_USER=$(grep -Po '^FTP_USER=\K.*' .env)
FTP_PASSWORD=$(grep -Po '^FTP_PASSWORD=\K.*' .env)
FTPS_URL=$(grep -Po '^FTPS_URL=\K.*' .env)

# Upload one file through verified FTPS
curl --ssl-reqd --ftp-pasv -T script.js -u "$FTP_USER:$FTP_PASSWORD" "$FTPS_URL"

# Upload multiple files at once through verified FTPS
curl --ssl-reqd --ftp-pasv -T "{index.html,style.css,script.js,.htaccess,favicon.ico}" -u "$FTP_USER:$FTP_PASSWORD" "$FTPS_URL"
```
