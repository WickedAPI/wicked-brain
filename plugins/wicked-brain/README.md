# Wicked Brain

A plain-markdown memory vault that Claude Code, Codex and Google Antigravity share. Your notes are ordinary `.md` files in a folder you choose; Wicked Brain adds fast ranked search, safe writes, duplicate and freshness checks, and optional proactive recall.

## What you get
- **Slash commands:** `/brain-init`, `/brain-find`, `/brain-save`, `/brain-capture`, `/brain-health`, `/brain-merge`, `/brain-reconcile`, `/brain-fork`, `/brain-reindex`, `/brain-sync`.
- **MCP server:** a local `wicked-brain` stdio server (ranked vault search and note reads). It starts with `uv` and reads only the vault folder you configure.
- **Hooks:** a check that notes you write follow the vault rules, a small brief of relevant notes added to your prompt (proactive recall), and an optional background sync.

## Setup
1. Install [uv](https://docs.astral.sh/uv/) so `uv` is on your PATH.
2. Install the plugin: `/plugin install wicked-brain --marketplace WickedAPI/wicked-brain`, then set **Vault location** to a folder (new or existing).
3. In a new session run `/brain-init`, then try the examples below.

## Try it
- "Save what we decided about the database migration to my vault." (`/brain-save`)
- "What do I already know about the Stripe webhook setup?" (`/brain-find`)
- "Run a health check on my vault and list anything stale or duplicated." (`/brain-health`)

## What leaves your machine
Nothing by default. Everything stays in your vault folder.

- **Proactive recall** reads your vault locally and adds at most 4 short notes to a prompt. It never contacts a server. Turn it off in the plugin settings.
- **Background auto-save** (an unattended headless agent with file tools only, no shell, no network) is **off** by default.
- **Sync** is **off** by default and only runs if you set a sync URL, token and passphrase. Notes are encrypted on your device with your passphrase before upload; the server stores ciphertext and cannot read them. Auto-sync is a separate opt-in. Sync is meant for a server you run yourself; the server code is in the repo under `sync_server/`.

## Support and privacy
- Support: support@wickedapi.com or https://github.com/WickedAPI/wicked-brain/issues
- Privacy policy: https://brain.wickedlabs.gg/privacy.html
- Security reports: email support@wickedapi.com with "security" in the subject.

Source and licence (MIT): https://github.com/WickedAPI/wicked-brain
