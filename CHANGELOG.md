# Changelog

All notable changes to Third Brain. Versions follow [semantic versioning](https://semver.org/). The app version is
`version` in `app/package.json`; the desktop app (`desktop/package.json`) keeps the same number.

## 0.1.11 - 2026-12-17

- **Claude.ai:** each account card and the **Accounts** list now name the organizations that the login syncs. One
  login can belong to several organizations; all of them were already synced, but the page showed only the email,
  so a second organization looked missing.

## 0.1.10 - 2026-12-11

- **Remote access:** new setting **Let apps register themselves** (off by default). Claude.ai and ChatGPT then connect
  with only the address, without a client ID typed by hand. Every new app still needs your approval in GBrain admin,
  where you also choose the source it may read. Applies only while a tunnel is on.

## 0.1.9 - 2026-11-14

- **EzyChat and WhatsApp:** their notes now reach the brain. The sync wrote them but never committed or indexed
  `inbox/ezychat/` and `inbox/whatsapp/`, so `recall` could not find them and a later run started a new note
  instead of updating the chat's own. Notes already written are committed and indexed on the next run.
- **Portal:** opening an EzyChat or WhatsApp note from **Sync runs** no longer shows "That is not a synced note."

## 0.1.8 - 2026-11-03

- **EzyChat:** the **Add EzyChat** dialog no longer shows "Counting chats..." for ever before EzyChat is connected.
  Until the sign-in, each history choice shows the cost per chat, as in the Gmail dialog. When EzyChat is already
  connected, the dialog is called **Reconnect EzyChat**.

## 0.1.7 - 2026-11-03

- **EzyChat connector:** the customer chats of an EzyChat team inbox (Lite or Enterprise, any number of inboxes)
  become notes, one per chat per month in `inbox/ezychat/chats/` (`source: ezychat-sync`), through EzyChat's own MCP
  server (read-only). **Connect** uses EzyChat's sign-in: the portal registers itself, an EzyChat admin approves
  **Third Brain**, and the token is stored encrypted on this computer (no token to copy). The address is accepted with
  or without `/mcp`. Own **Sync every** and history window (1 month by default); at most 40 chats and 50 EzyChat calls
  a run, the rest in the next runs. A refused token shows **Reconnect**; a rate limit waits for the next run; a
  problem with EzyChat never stops the other feeds. Phone numbers never reach a note: chats are named by their chat
  name, and note ids use a hash of the chat id.

## 0.1.6 - 2026-11-02

- **Claude.ai:** one very long chat no longer stops the whole account. A chat that Claude.ai cannot send within
  45 seconds (a 20 MB chat took 50-100 seconds) is read again without the tool output, so its messages still become
  a note; only the documents that Claude wrote in that chat are left out. Errors from the claude.ai tab now show the
  real cause (for example "TimeoutError") instead of "Uncaught (in promise)".

## 0.1.5 - 2026-10-28

- **Portal:** **Reconnect** for Microsoft 365 now ends "Needs sign-in" at once. Before, the cards kept asking until
  the next scheduled run, and **Sync now** stayed off, so a successful sign-in looked like it did nothing. A token
  saved after the refused run now shows "Microsoft reconnected" and turns **Sync now** back on.

## 0.1.4 - 2026-10-24

- **Portal:** **Open in Obsidian** shows only on the laptop. On a phone or over the remote address the link did
  nothing, so the note and entity dialogs now hide it there.

## 0.1.3 - 2026-10-24

- **WhatsApp: all chats or chosen chats.** **All chats** turns every chat into notes, also chats that start later,
  except the chats you untick; **Chosen chats** keeps the old behaviour. **Tick all shown** / **Untick all shown**
  act on the search and filter.
- **WhatsApp: history window.** Like Gmail and the AI chats: 1 month by default, 6 months, 1 year or 2 years, with
  counts and cost per choice; messages older than the window are passed over.

## 0.1.2 - 2026-10-24

- **Portal:** one missed status check no longer shows "Failed to fetch"; the portal shows Offline only after three
  missed checks in a row, with a readable message, and removes that message as soon as the portal answers again.
- **WhatsApp connector (unofficial):** a read-only linked device (QR code, like WhatsApp Web; Baileys) stores text
  messages of all chats encrypted in the state folder; only the chats turned on under **Chats to include** become notes,
  one per chat per month in `inbox/whatsapp/chats/`. Disconnect unlinks the device and deletes the store.
- **Microsoft sign-in:** when Microsoft refuses the saved sign-in, the portal shows Microsoft's reason and code and
  since when; the desktop app shows one "Microsoft sign-in needed" notice instead of one notice per failed run.
- **Install:** README Quick start and a full [install guide](docs/install.md) with troubleshooting;
  `scripts/windows/setup-scheduler.ps1` sets up the Docker sync schedule; `config init --client-id --tenant-id`;
  `THIRDBRAIN_PORT` changes the portal port; `install-gbrain.ps1` no longer adds a stdio GBrain server per agent
  (it locked out the portal's GBrain).

## 0.1.1 - 2026-10-20

- **Security:** fixes for all 10 findings of the first CodeQL code scan: the desktop "not running" page goes back
  only to the portal address, code sent to the Claude.ai browser takes its values as arguments, browser hosts are
  compared exactly, and HTML from Teams messages and attachments is reduced to plain text safely.
- **Project:** CI tests on every pull request; protected main branch (pull requests, checks, review); code owners;
  CodeQL code scanning; Dependabot with a 14-day cooldown for version updates; security policy and contributing guide.

## 0.1.0 - first release

- **Connectors:** Outlook mail (with attachment text), Teams chats and channels, meetings (transcript, or invite and
  meeting chat), Claude.ai (several accounts, each with its own sign-in) and ChatGPT chats. Each connector has its
  own sync interval; a history window with a usage estimate decides how far back the chat connectors read.
- **Note writer:** ChatGPT subscription (experimental), OpenAI API or Claude API, chosen on the Settings page.
- **Decision model:** optional TypeSafe Jev check of each new conversation, so the note writer skips what is
  clearly not worth keeping or clearly personal.
- **Entities and links:** pages for people, companies and projects, topic pages for common tags, related notes from
  a local embedding model, and duplicate pages merged automatically or after a model check (with Undo).
- **Dream:** nightly upkeep (related notes, duplicate check, entity rebuild, GBrain links and embeddings).
- **Search:** one shared GBrain server (keyword and semantic search, MCP) for Claude, ChatGPT, Claude Code and Codex.
- **Remote access:** Cloudflare tunnel (quick or named) on one public address, device sign-in links, GBrain OAuth
  for Claude.ai and ChatGPT, and security hardening (laptop-only settings, no logs over the tunnel).
- **Portal:** installable as an app (PWA) and usable on a phone; Notes, Sync runs, Entities, Usage, Vault backup
  (commit and push on a schedule), Remote access and Settings pages.
- **Desktop app:** Windows window and tray icon for the portal, with a Windows installer.
- **Updates:** the Settings page shows when a new release is on GitHub; a clean git checkout updates itself from
  the portal (fast-forward only, after the running sync finishes).
- **Gmail connector:** Primary inbox and Sent mail over IMAP (`imap.gmail.com:993`) with the Gmail address and an
  app password, no Google Cloud project. The add form guides through 2-Step Verification, the app password and IMAP,
  tests the sign-in before saving, and stores the password encrypted on the computer. Gmail threads become notes in
  `inbox/email/gmail/` with the same filters, decision model, attachment text, entities and related notes as Outlook
  mail; history window 1 month to 2 years (default 1 year), interval 15 minutes, a "Gmail" tab on the Notes page.
  The connected address counts as the owner. New dependencies: `imapflow` 2.2.5 and `mailparser` 3.9.35.
- **Gmail: What to include:** on the Gmail page, choose Primary, Sent, Important mail from the other tabs (these three
  by default), Updates, Promotions, Social, Forums and your own labels. Each choice shows how many messages it finds
  in the history window, and the card shows the AI use for the chosen mix before you save. Other choices (or the new
  default) make the next run read the window again; mail already in the brain is skipped.
