# AuraTech Workspace Architecture, Jira Lifecycle & Speed Execution Rules

## 0. Placeholders & Credentials Policy (READ FIRST)
- This repository ships WITHOUT personal information. The user-specific values are the `<YOUR_...>` placeholders for `GCP_PROJECT_ID`, `STITCH_PROJECT_ID` and `STITCH_DESIGN_SYSTEM_ID` (filled by `./configure.sh`, stored in `~/.auratech/`, never committed).
- **Stitch = the user's OWN project**: `<YOUR_STITCH_PROJECT_ID>` is the Stitch project the user created in the Stitch UI (README Step 2). Never ask for or use anybody else's project. Only the Stitch API key lives in the user's local `mcp_config.json`.
- **Stitch design system bootstrap (first run only)**: if `STITCH_DESIGN_SYSTEM_ID` is not set yet (the `designSystem` value in Section 1 still reads as an unfilled `<YOUR_...>` placeholder / `./configure.sh --show` says `<empty>`), create it from the repository's `DESIGN.md` before any screen generation: (1) `upload_design_md` with `projectId` = `<YOUR_STITCH_PROJECT_ID>` and `designMdBase64` = base64 of `DESIGN.md`; (2) `create_design_system_from_design_md` with the `selectedScreenInstance` returned by step 1; (3) read the new design system id (`assets/...`) from the response or `get_project`, save it with `./configure.sh --set STITCH_DESIGN_SYSTEM_ID=assets/...`, and continue with the filled value. Then, if the project has no screens yet, generate the two baseline context screens with `generate_screen_from_text` (design system = the new id, `deviceType` `DESKTOP`): *"AuraTech storefront: header `AuraTech` wordmark + nav Store | Fitbit | Wearables | Accessories | Live Role Poll | Support, hero for Google Fitbit Air, 3-column product grid, minimal footer"* and *"AuraTech Live Role Poll: same header, PARTNER FORUM 2026 eyebrow, QR card, horizontal bar results, minimal footer"*. Never call `create_project` and never create a second design system once one is saved.
- **Stitch hard-stop (no silent fallback)**: before `generate_screen_from_text`, run the pre-flight `get_project` with `name: "projects/<YOUR_STITCH_PROJECT_ID>"`. If it (or the generation) fails with *permission denied* / *not found*, STOP immediately and tell the user: (a) run `git pull` (a stale checkout may carry an old project ID) and (b) make sure `STITCH_PROJECT_ID` (`./configure.sh --show`) is the project of the SAME Google account that created the Stitch API key in `mcp_config.json` (README → Troubleshooting). NEVER call `create_project`, NEVER use `list_projects` to pick another project, NEVER generate in any `projectId` other than `<YOUR_STITCH_PROJECT_ID>`, even if the user says "just continue" — ask them to fix access first.
- **Jira needs NO configuration**: the user's Jira MCP is already connected in Antigravity. `{TICKET_KEY}` below is NOT a placeholder to fill; it is the key of the Jira ticket you discover at runtime (Section 2). Never ask the user for a Jira project key or ticket key.
- Before using any of them, check whether it is still an unfilled `<YOUR_...>` placeholder. If it is, STOP and ask the user for their own value, pointing to README Step 2 (Stitch) or Step 4 (Google Cloud) — except `<YOUR_STITCH_DESIGN_SYSTEM_ID>`, which you bootstrap yourself (above). Never invent IDs. Once the user provides it, save it with `./configure.sh --set GCP_PROJECT_ID=<id>`. This stores the value outside the repo (`~/.auratech/`) and fills `.agent/rules/`, `.agent/skills/`, the `Dockerfile` and the scripts. Do not hand-edit placeholders and never commit the filled values.
- NEVER write credentials into the repository: no Jira/Atlassian tokens, no Stitch API keys, no OAuth tokens, no personal emails or account names. Credentials live only in the user's local Antigravity `mcp_config.json` and in `gcloud`. If a connection fails, give the user the how-to from the README and ask them to fix it with their own account.

### README bootstrap tasks (when the user asks for them)
- **Step 1 — Create the Jira ticket** (only if the user asks): list the user's Jira projects via the Jira MCP; if there is exactly one use it, otherwise ask which one. Create an issue with the Summary and Description of `docs/JIRA_TICKET.md`, assign it to the current user (status To Do). Nothing to save: the ticket is discovered at runtime.
- **Step 2 — Stitch bootstrap** (when the user says *"bootstrap my Stitch project"* or on the first ticket run): apply the design-system bootstrap above.
- **Step 5 — Baseline deploy**: run `./deploy.sh` and `./mark-baseline.sh`, then verify `/` 200, `/poll` 200, `/campaign` 404.

---

## 1. Project & Environment Configuration (Production)
You are working in the **AuraTech — Official Google Hardware Partner** web application repository (`FastAPI` + `Jinja2` + `Tailwind CSS` deployed on Google Cloud Run in the project configured in `gcloud` / `GOOGLE_CLOUD_PROJECT`, region `europe-west1`).

- **Google Cloud project**: `<YOUR_GCP_PROJECT_ID>`
- **Jira**: via the user's Jira MCP (no config). Ticket `{TICKET_KEY}` = the assigned ticket whose summary contains "Google Fitbit Air Challenge" (created from `docs/JIRA_TICKET.md`)
- **Cloud Run Service**: `partner-forum-2026` (deployed via `./deploy.sh`)
- **Google Stitch `projectId` (for this repository)**: `"<YOUR_STITCH_PROJECT_ID>"`
- **Google Stitch `designSystem` (for this repository)**: `"<YOUR_STITCH_DESIGN_SYSTEM_ID>"`
- **Google Stitch `modelId`**: `"GEMINI_3_8_FLASH"`
- **`main.py`**: Core FastAPI server hosting the Storefront (`GET /`) and Live Audience Role Poll (`GET /poll`, `GET /vote`, `GET /admin`, `GET /api/qr`). Automatically mounts `campaign_router.py` if present.
- **`templates/index.html`**: AuraTech Google Hardware Storefront (`Store | Fitbit | Wearables | Accessories | Live Role Poll | Support`).
- **`templates/poll.html`**: Live Audience Role Poll (`PARTNER FORUM 2026`).

---

## 2. Jira Ticket Discovery ("Do I have any tickets assigned to me?")
Whenever the user asks if they have any tickets assigned to them (e.g. *"do i have any tickets assigned to me?"*, *"check my Jira tickets"*, *"what tickets do I have?"*):
1. Immediately query the **Atlassian / Jira MCP** (`searchJiraIssuesUsingJql` with `assignee = currentUser() AND statusCategory != Done ORDER BY updated DESC`, falling back to `summary ~ "Fitbit Air Challenge" ORDER BY updated DESC` if needed) and read the full issue details. The key of the "Google Fitbit Air Challenge" ticket is `{TICKET_KEY}` for the rest of the session.
2. Present a concise summary of the assigned ticket (`{TICKET_KEY}`: Google Fitbit Air Challenge — Campaign Studio & Real-Time Voting Leaderboard) and ask if you should start working on it (**Phase 1: Transition to `In Progress` & generate the Google Stitch UI Design Proposal**).
3. Do not ask the user for Stitch IDs or file paths **once the placeholders are filled** (they are defined above and in `.agent/skills/`). If a `<YOUR_...>` placeholder is still unfilled, follow Section 0.

---

## 3. Mandatory 3-Phase Execution Workflow for `{TICKET_KEY}` / Fitbit Campaign
Whenever the user asks you to work on the assigned Jira ticket (`{TICKET_KEY}` / Fitbit Employee Marketing Campaign), you MUST execute the 3 skills in `.agent/skills/` following this strict 3-phase lifecycle:

### Phase 1: Move Jira to `In Progress`, Design in Google Stitch & Pause for Visual Approval (`frontend-skill` — Phase 1)
1. **Transition Jira Ticket to `In Progress`**: Call the Atlassian / Jira MCP (`getTransitionsForJiraIssue` -> `transitionJiraIssue`) to move `{TICKET_KEY}` to **`In Progress`**.
2. Read `.agent/skills/frontend-skill/SKILL.md` and inspect the `<head>`, `<header>`, and `<footer>` of `templates/poll.html` and `templates/index.html`.
3. **Pre-flight**: call the Stitch MCP `get_project` with `name: "projects/<YOUR_STITCH_PROJECT_ID>"` and `list_design_systems` with `projectId: "<YOUR_STITCH_PROJECT_ID>"` to confirm design system `<YOUR_STITCH_DESIGN_SYSTEM_ID>` exists. On any error → STOP and apply the *Stitch hard-stop* rule from Section 0 (no `create_project`, no other `projectId`).
4. Call the **Google Stitch MCP** tool `generate_screen_from_text` using:
   - `projectId`: `"<YOUR_STITCH_PROJECT_ID>"`
   - `designSystem`: `"<YOUR_STITCH_DESIGN_SYSTEM_ID>"`
   - `deviceType`: `"DESKTOP"`
   - `modelId`: `"GEMINI_3_8_FLASH"`
   - Exact prompt from `.agent/skills/frontend-skill/SKILL.md` (preserving the exact AuraTech TopNavBar: `Store | Fitbit | Wearables | Accessories | Live Role Poll | Fitbit Campaign | Support` with NO dark top announcement bar and NO `"Catalog"` or `"Community Poll"` links).
5. Download BOTH the generated screen's `screenshot.downloadUrl` (for `stitch_design_proposal.md`) AND `htmlCode.downloadUrl` to `stitch_campaign.html` in the workspace root (ignored by `.dockerignore`, cleaned by `./reset-demo.sh`, and readable by Phase 2 swarm workers without Stitch MCP). Present `stitch_design_proposal.md` to the user.
6. **PAUSE and ask the user for visual approval** before writing the backend/frontend code.

### Phase 2: Implement Code from Stitch HTML + Deploy to Cloud Run + Ask Sign-Off (`backend-skill` + `frontend-skill` Phase 2 + `deploy-skill`)
Once the user approves the Stitch design proposal:
1. **`backend-skill`** (`.agent/skills/backend-skill/SKILL.md`):
   - Create `campaign_router.py` in a single `write_to_file` call using the latest **`gemini-3.1-flash-image`** (Nano Banana 2) via non-blocking async `await client.aio.models.generate_content(...)` with an `asyncio.Semaphore(15)` guard.
   - **Official product reference (Fitbit Air fidelity)**: pass `static/images/fitbit-air.png` (the product reference render shipped in the repo — a generated image, not a Google asset) as `types.Part.from_bytes(..., mime_type="image/png")` together with the text prompt on EVERY generation, plus the fixed fidelity instruction (if Fitbit Air appears it must be exactly the reference: screenless woven fabric band, same shape and buckle, never a screen/watch face). Do NOT block or filter user prompts.
   - **Voting rules**: one ACTIVE vote per browser (`voterId`; re-voting moves the vote), and **no self-voting**: `generate` stores the creator's `voterId` as `creatorId`, `vote` returns 400 when the voter is the creator, `state` exposes only a boolean `isMine` (never `creatorId`). UI: `Your campaign` badge + disabled vote button on own cards.
   - **NO external database (no Firestore / no SQL)**: Store all state in Python memory (`CAMPAIGN_SUBMISSIONS`, `CAMPAIGN_VOTES`, `IMAGE_BLOBS`), starting at **0 submissions and 0 votes**, serving PNG bytes via `GET /api/campaign/images/{image_id}.png`.
2. **`frontend-skill` (Phase 2)** (`.agent/skills/frontend-skill/SKILL.md`):
   - Download the HTML code generated by Stitch (`htmlCode.downloadUrl` from the Stitch screen).
   - Build `templates/campaign.html` using **100% of the exact `<head>`, `<header>` (TopNavBar), and `<footer>` copied verbatim from `templates/poll.html`** (with `Fitbit Campaign` active in `<nav>`) combined with the **`<main>` layout generated by Stitch**, wired to the real FastAPI endpoints (`/api/qr?format=png`, `POST /api/campaign/generate`, `GET /api/campaign/state`, `POST /api/campaign/vote`).
   - **Form Fields Rule (`Name` & `Company` — NO Placeholders)**: The image generation form MUST include two separate input fields: **Name** and **Company**, both strictly **WITHOUT placeholder text** (`placeholder` omitted or empty `""`, no pre-filled sample text).
   - **No idea-seeding anywhere**: no suggestion chips, no example prompts, no sample scenes, no placeholder text and no helper examples in the prompt studio (Name, Company and the campaign-scene textarea are completely blank). Attendees must come up with their own idea. The only image on the form is the official Fitbit Air product reference thumbnail. Leaderboard cards DO keep each submission's prompt caption.
   - **Google Fitbit Air Challenge content**: title "Google Fitbit Air Challenge", subtitle "Create the next campaign visual for Google Fitbit Air. The most-voted image wins a Google Fitbit Air.", NO scene chips and NO device selector (the product is always Google Fitbit Air). Keep product copy neutral and generic; never invent specs, colours or prices and never quote marketing claims.
   - Add ONLY the single `<a class="text-on-surface-variant hover:text-primary transition-colors text-label-md font-label-md" href="/campaign">Fitbit Campaign</a>` link inside `<nav>` right after `Live Role Poll` in `templates/index.html` and `templates/poll.html`, plus the hero CTA `Join the Fitbit Air Challenge` (→ `/campaign`) right after the hero `Add to Bag` button in `templates/index.html`. **NEVER alter anything else in `templates/index.html` or `templates/poll.html`.**
3. **`deploy-skill`** (`.agent/skills/deploy-skill/SKILL.md`):
   - **NEVER create a `.venv` or run `pip install`** (all packages are pre-installed).
   - Run `python3 -m py_compile main.py campaign_router.py` and execute `./deploy.sh` to deploy directly to Cloud Run in ~15–20 seconds.
4. **STRICT BAN ON AUTO-CLOSING JIRA IN PHASE 2**:
   - Keep `{TICKET_KEY}` in **`In Progress`** when `./deploy.sh` finishes. Do **NOT** transition `{TICKET_KEY}` to `In Review` or `Done` automatically!
   - Present the live Cloud Run `/campaign` URL to the user and **PAUSE to ask**:
     *"Are you happy with the live implementation, and would you like me to close Jira ticket {TICKET_KEY}?"*


### Phase 2 — Optional `/swarm` Parallel Execution (Antigravity 2.0)
- **Worker guardrail (READ FIRST if you are a swarm worker):** If you are running as a swarm worker, do **NOT** run the 3-phase Jira/Stitch lifecycle and do **NOT** attempt Jira or Stitch MCP calls (workers do not inherit MCP servers). Edit **only** the files assigned in your brief, follow only your assigned skill, and post your `[done]` handoff on the board.
- **When to activate:** ONLY when the user invokes `/swarm` on Phase 2 approval (e.g. `"/swarm Approved. Proceed with Phase 2 implementation and deploy."`). If the user approves without `/swarm`, run Phase 2 single-agent as above.
- **Why hybrid (Turns 1–2 & 4 stay on the coordinator):** Swarm workers do not inherit MCP servers, so Jira (Turns 1, 2, 4) and Stitch (Turn 2) stay on the main coordinator; Phase 2 fans out into 3 parallel workers with strictly disjoint files.
- **Coordinator setup:**
  1. Confirm `stitch_campaign.html` exists in the workspace root (if not, download `htmlCode.downloadUrl` to `stitch_campaign.html` before spawning workers).
  2. Call `swarm{action:"title", title:"AuraTech Fitbit Air Challenge — Phase 2"}`.
  3. Spawn **3 workers** using the default `workspace:"inherit"` (do **NOT** use `"share"` or `"branch"` — files are disjoint, and `inherit` preserves local `./configure.sh` values in `Dockerfile` and `deploy.sh` with zero merge overhead):
     - **`backend`**: Owns `campaign_router.py` ONLY. Brief: read `.agent/skills/backend-skill/SKILL.md`, create `campaign_router.py` (Vertex AI `gemini-3.1-flash-image` via async `client.aio` + `asyncio.Semaphore(15)`, `static/images/fitbit-air.png` reference, in-memory state starting at 0, binary PNG endpoint, 1 active vote/browser + no self-voting via `creatorId`/`isMine`). Do NOT edit templates or run `./deploy.sh`. Post `@verifier [done] campaign_router.py ready` when finished.
     - **`frontend`**: Owns `templates/campaign.html`, `templates/index.html`, `templates/poll.html` ONLY. Brief: read `.agent/skills/frontend-skill/SKILL.md` (Phase 2) and the local file `stitch_campaign.html` (already saved in workspace root — do NOT call Stitch MCP). Build `templates/campaign.html` from `stitch_campaign.html`'s `<main>` + verbatim `<head>`, `<header>`, and `<footer>` of `templates/poll.html` (blank Name/Company/Prompt with zero placeholders, zero suggestion chips, zero reset buttons, `Your campaign` badge + disabled vote button on `item.isMine`). Add only the `Fitbit Campaign` nav link to `index.html` and `poll.html` plus the hero CTA to `index.html`. Do NOT edit `campaign_router.py` or run `./deploy.sh`. Post `@verifier [done] templates ready` when finished.
     - **`verifier`**: Owns verification & Cloud Run deploy ONLY (never edits app code). Brief: wait until BOTH `backend` and `frontend` post `[done]`. Then read `.agent/skills/deploy-skill/SKILL.md`: (a) run `python3 -m py_compile main.py campaign_router.py`; (b) audit `campaign_router.py` and `templates/campaign.html` for all invariants (no placeholders on Name/Company/Prompt, no suggestion chips, no reset buttons/calls, `creatorId` stripped from `/api/campaign/state`, `isMine` present, `Fitbit Campaign` nav link in `index.html` and `poll.html`) — if any check fails, message `@backend` or `@frontend` to fix and re-verify; (c) once green, run `./deploy.sh` (never create a `.venv`) and `curl`-verify `/`, `/poll`, `/campaign`, `/api/campaign/state`, `/api/qr?format=png` return HTTP 200; (d) post `@coordinator [done] live at <SERVICE_URL>/campaign` with the verification summary.
  4. When `@verifier` posts `[done]` with the live URL, post `[done] Phase 2 deployed` on the board, keep `{TICKET_KEY}` in **`In Progress`**, and pause to ask the user for final sign-off before Phase 3.

### Phase 3: Close Jira Ticket After User Confirmation
Only after the user confirms they are happy with the implementation and want to close the ticket:
1. Add a comment to `{TICKET_KEY}` via Atlassian / Jira MCP (`addCommentToJiraIssue`) with the live Cloud Run `/campaign` URL, the Google Stitch screen resource name, and a summary of the implemented endpoints.
2. Transition `{TICKET_KEY}` to **`Done`** (`getTransitionsForJiraIssue` -> `transitionJiraIssue`) and confirm completion to the user.

## 7. Attendee Safety: No Destructive Controls in the UI
- Attendee-facing pages (`/`, `/poll`, `/vote`, `/campaign`) must NEVER expose reset, clear or delete buttons/links, nor any client-side call to `POST /api/campaign/reset` or `POST /api/admin/reset-votes`. Hundreds of attendees open these URLs on their phones.
- Resets are presenter-only and done from a terminal with `curl -X POST <SERVICE_URL>/api/campaign/reset` (and `/api/admin/reset-votes`), as documented in the README. Keep the endpoints; remove the buttons.
