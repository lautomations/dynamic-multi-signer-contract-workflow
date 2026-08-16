# Buggy Canarias — Contract Automation (n8n)

Two n8n workflows that together handle the full lifecycle of a rental contract for a buggy tour operator: generating and sending the signed contract, and giving guides offline access to everything on the day of the trip.

## Workflows

### 1. `Contract`
Trigger: Tally form submission (driver count, names, license photos front/back, license number & validity, date of birth, signature, country — repeated per driver).

Flow:
1. **Branch by driver count (1–4)** — a `Switch` node routes the submission down one of four paths, since each path needs a different number of signature/license slots filled.
2. **Generate the contract** — copies a bilingual (Spanish/French) Google Docs template and fills in driver details via the Google Docs API.
3. **Insert signatures & license photos** — uploads each driver's signature and license images and inserts them into the correct spot in the copied document.
4. **Archive** — uploads the front/back license photos to Dropbox, organized by date and time-of-day (Morning/Sunset).
5. **Log** — appends a row to a Google Sheet for record-keeping.
6. **Notify** — emails the signed contract link to the client and to the business owner.

### 2. `Download contracts for today (Morning or Sunset)`
Purpose: guides run tours without reliable WiFi, and may be stopped by police who need to see a driver's contract and license on the spot. This workflow gives the guide **one link** that bundles everything needed for that day's session (Morning or Sunset), so it can be opened and downloaded to a phone before departure.

Flow:
1. A **webhook** is hit (e.g. from a phone home-screen shortcut).
2. It creates a **public Dropbox shared link** for that day's folder (`{date} Morning` or `{date} Sunset`, chosen automatically based on the time of day).
3. If a link already exists for that folder, it falls back to listing existing shared links instead of erroring.
4. The guide's browser is **redirected straight to the download**.

## Challenges

**Matching images to the correct document tab.** The contract template is a single Google Doc with multiple tabs — one per language (Spanish, French) — and each tab has its own pre-placed inline image placeholders. Every signature and license photo has to be pushed to the specific `inlineObjectId` that belongs to the *correct* tab, not just anywhere in the document. With up to 4 drivers per booking, that's up to 4x the image/tab pairs to get right per contract, and getting the mapping wrong meant a photo landing in the wrong language section or the wrong driver's slot.

**Keeping folders consistent across services.** Contracts live in Google Drive, license photos and signatures live in Dropbox, and both need to be discoverable later by the same key: date + Morning/Sunset. Getting the naming and folder structure consistent across two different storage providers (so the "download everything for today" workflow can reliably find it all with one lookup) took some iteration.

## Setup

Both workflows use n8n credential references, not hardcoded secrets — but the resource IDs below are placeholders and need to be swapped for your own:

| Placeholder | What it is |
|---|---|
| `YOUR_CONTRACT_TEMPLATE_DOC_ID_1..4` | Google Doc template IDs (one per driver-count variant) |
| `YOUR_TRACKING_SHEET_ID` | Google Sheet used for the booking log |
| `YOUR_DRIVE_FOLDER_ID_1/2` | Drive folders where contracts are stored |
| `YOUR_PERSONAL_EMAIL` / `YOUR_BUSINESS_ACCOUNT` | Credential labels — reconnect your own OAuth accounts under n8n's Credentials tab |
| `YOUR_N8N_INSTANCE_ID` | Only relevant if you're comparing against another n8n instance; safe to ignore |

You'll need active OAuth2 credentials in your n8n instance for: Tally, Google Drive, Google Docs, Google Sheets, Gmail, and Dropbox.

## ⚠️ Security note before you deploy this

The download workflow's webhook has **no authentication** and generates a **publicly-visible** Dropbox link to a folder containing driver's license photos and signed contracts (real PII). Right now, anyone who knows (or guesses) the webhook URL can trigger it and get that link — the URL pattern itself isn't secret once this repo is public.

Before running this for real, consider:
- Adding a shared secret / query token check at the top of the webhook, so only your guides' shortcut can trigger it
- Restricting the Dropbox shared link's visibility instead of `"public"` (e.g. team-only, or password-protected if your Dropbox plan supports it)
- Setting a short expiry on the generated shared link

This doesn't block you from publishing the *workflow logic* — it's a config change, not a code change — but it's worth fixing before the webhook goes live in production, not just before the repo goes public.
