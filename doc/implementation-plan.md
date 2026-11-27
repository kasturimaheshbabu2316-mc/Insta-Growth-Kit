# Implementation Plan: Insta Growth Kit

> **Source References:** [problemstatement.md](problemstatement.md) | [architecture.md](architecture.md)  
> **Working Method:** Build in sequential phases with Cursor or Antigravity. After each phase, ask the assistant to explain the new files/API calls and verify the phase gate before moving to the next phase.

---

## 1. Phase Overview & Dependency Map

```mermaid
flowchart LR
    P0["Phase 0: Platform Pre-Flight & Setup"] --> P1["Phase 1: Ad Assets & Reel Publish (M1-M2)"]
    P1 -->|"Wait 48h+ for Insights (Run P2 in parallel)"| P1B["Phase 1B: 48h Insights & 3 Improvements (M2)"]
    P0 --> P2["Phase 2: Worker Scaffold & Offline Tests"]
    P2 --> P3["Phase 3: Live Comment-to-DM Bot (M3)"]
    P1 -->|"Live Reel IG_MEDIA_ID"| P3
    P3 --> P4["Phase 4: Follow-Up QA, Handoff & Sheets (M4)"]
    P1B --> P5["Phase 5: Handover Guide, Demo & Sign-Off (M4)"]
    P4 --> P5
```

| Phase | Milestone | Goal | Entry Prerequisite | Exit Gate / Proof |
| --- | --- | --- | --- | --- |
| **Phase 0** | Pre-Flight | Lock product, permissions, accounts, and API access | Real product & shop owner contact | Written permission, Fact Card draft, verified Meta/Gemini/Cloudflare/Google accounts |
| **Phase 1** | M1 & M2 | Create 3 ad images, voiceover, and publish 15s Reel; review 48h+ Insights | Phase 0 owner sign-off | 3 ad images (9:16 & 1:1), voiceover, public Reel URL, 48h+ Insights screenshot + 3 improvement ideas |
| **Phase 2** | M3 (Offline) | Scaffold Worker, mock client, classifier, guardrails, and unit tests | Phase 0 tooling installed | `>= 25 / 30` test comments classified accurately; all guardrail unit tests passing |
| **Phase 3** | M3 (Live) | Deploy Cloudflare Worker Cron bot and verify real Comment-to-DM | Phase 1 Reel ID + Phase 2 tests passing | `DRY_RUN` verified; live screen recording of 1 real comment -> 1 private reply (no duplicates) |
| **Phase 4** | M4 (Build) | Add Fact Card follow-up QA, human handoff, and Google Sheets lead capture | Phase 3 live bot working | Known FAQ answered, unknown handed off, Apps Script logging `>= 10` lead rows in Google Sheet |
| **Phase 5** | M4 (Finish) | Complete handover guide, 60–90s demo, and final acceptance audit | Phase 1B + Phase 4 complete | One-page `doc/handover-guide.md`, 60–90s demo video, all 10 checklist items checked |

---

## 2. Phase-by-Phase Execution Plan

### Phase 0: Platform Pre-Flight & Account Readiness

**Objective:** Eliminate platform surprises early by verifying permissions, endpoints, credentials, and business approval before writing integration code.

#### Phase 0 Tasks

1. **Product & Owner Alignment**
   - Pick **one real product** and take **3–5 clear phone photos** (showing authentic packaging, label, logo, and colors).
   - Get **written permission** from the shop owner before publishing content or running automation for their business.
   - Confirm exact **price**, **active offer**, **product link**, **sizes/variants**, **delivery terms**, **store hours**, and **location** to populate `config/fact-card.json` later.
2. **Meta / Instagram Platform Verification (Critical Pre-Check)**
   - Ensure the Instagram account is a **public Instagram Professional account** (Business or Creator).
   - Set up a Meta Developer App and verify **currently applicable** rules for:
     - Authentication path (**Instagram Login / Business Login for Instagram** vs **Facebook Login**).
     - Exact permission scopes needed (e.g., basic profile, manage comments, manage messages).
     - Exact Graph host (`graph.instagram.com` vs `graph.facebook.com`), API version, comment-listing endpoint, private-reply (`recipient.comment_id`) endpoint, and DM follow-up/webhook endpoints.
     - Confirmation of the **7-day private-reply eligibility window**, **24-hour customer DM window**, rate limits, and token expiry/refresh procedure.
3. **External Services & Local Tooling**
   - Create/verify **Cloudflare** account and install Wrangler CLI (`npx wrangler --version`).
   - Create a **Gemini API** key in Google AI Studio and confirm current supported text and speech model names (do not hardcode legacy/conflicting model versions).
   - Create a dedicated **Google Sheet** with a `Leads` tab and header row matching `doc/architecture.md` Section 5.6.
   - Verify Node.js / TypeScript toolchain and repository `.gitignore` (ensure `.dev.vars`, `.env*`, `node_modules/`, and `.wrangler/` are ignored).

#### Phase 0 Exit Gate

- Written owner permission + confirmed product Fact Card notes.
- Verified checklist of Meta endpoints, permissions, auth flow, and token refresh notes saved for Phase 3/4.
- Working Gemini API key, Cloudflare CLI login (`npx wrangler whoami`), and empty Google Sheet ready.

---

### Phase 1: Creative Assets, Reel Publishing & Insights (Milestones 1 & 2)

**Objective:** Produce honest, owner-approved creative assets, publish a 15-second Reel with a `"Comment PRICE"` CTA, and measure real performance after 48+ hours.

> **Schedule Tip:** Immediately after publishing the Reel in Step 4, start **Phase 2** while the 48-hour Insights clock runs in the background.

#### Phase 1 Tasks

1. **Ad Images & Formats (Milestone 1)**
   - Use the **Gemini app** to turn the 3–5 phone photos into **three styled ad images** while keeping real labels, logos, colors, and product claims unchanged.
   - Save a **before-and-after comparison image** showing original photo vs styled ad.
   - Use **Canva** to create `9:16` and `1:1` ad layouts with the **owner-approved price/offer text** (no invented discounts) and record the shop/page name.
2. **AI Voiceover (Milestone 1)**
   - Write a crisp ~15-second script matching the Reel visuals and `"Comment PRICE"` CTA.
   - Generate the audio in **Google AI Studio speech generation** using an available supported voice model and save the exported voiceover file.
3. **Reel Assembly & Publishing (Milestone 2)**
   - Edit a **15-second, watermark-free Reel** in the **Instagram Edits** app:
     - Hook in the first **2 seconds**
     - Clear product showcase + approved offer
     - Spoken and on-screen `"Comment PRICE"` CTA
   - Publish to the eligible public Instagram Professional account (including any required paid/sponsored disclosure) and copy the published Reel link and `IG_MEDIA_ID`.
4. **Phase 1B — 48h+ Insights Review (After >= 48 Hours)**
   - Capture screenshots of **Instagram Insights** showing views, watch time, shares, and saves.
   - Write **three specific, concrete improvements** for the next Reel (for example: hook phrasing, pacing in seconds 0–2, text contrast, or CTA timing).

#### Phase 1 Exit Gate

- Deliverables ready: 3 ad images (`9:16` & `1:1`), price sticker/overlay, voiceover file, shop/page name, before-and-after image, public 15s Reel URL, and (after 48h) Insights screenshot + 3 improvement notes.

---

### Phase 2: Worker Scaffolding, Core Logic & Offline Tests (Milestone 3 Foundation)

**Objective:** Build and thoroughly test all core automation logic offline using mocks and deterministic fixtures before calling live Instagram APIs.

#### Phase 2 Tasks

1. **Project & Config Scaffolding**
   - Initialize `package.json`, `tsconfig.json`, and `wrangler.jsonc` (with `triggers.crons = ["* * * * *"]`, `kv_namespaces` binding `BOT_STATE`, and `[vars]` for `IG_MEDIA_ID`, `IG_USER_ID`, `META_GRAPH_BASE_URL`, `META_GRAPH_VERSION`, `GEMINI_MODEL`, `MAX_COMMENTS_PER_RUN`, and `DRY_RUN`).
   - Add `@google/genai` (`>= 3.5.0`) and test tooling (e.g., `vitest`).
   - Create `.dev.vars.example` (template only — never commit `.dev.vars`).
   - Create `src/types.ts` defining `Env`, `InstagramComment`, `CommentIntent`, `ClassificationResult`, `GuardDecision`, `FactCard`, `FollowUpResult`, and `LeadRecord`.
2. **Shop Configuration Files**
   - Create `config/fact-card.json` from Phase 0 owner-approved facts.
   - Create `config/blocklist.json` with sample blocked abuse terms and test blocked account handles/IDs.
3. **Mock Instagram Adapter (`src/modules/instagramClient.ts`)**
   - Define the `IInstagramClient` interface (`listComments`, `sendPrivateReply`, `listRecentDmMessages`, `sendDirectMessage`).
   - Implement `MockInstagramClient` backed by local fixture comments/messages and an in-memory outbound log for unit/E2E testing.
4. **Comment Fetcher (`src/modules/commentFetcher.ts`)**
   - Implement `fetchUnseenComments(...)` to fetch comments, exclude self-comments (`comment.from.id === env.IG_USER_ID`), skip `comment_id` keys already in KV, sort oldest-first, and cap to `MAX_COMMENTS_PER_RUN`.
5. **Comment Classifier (`src/modules/commentClassifier.ts` & `src/prompts/classifierPrompt.ts`)**
   - Implement deterministic spam/blocklist pre-filter + Gemini classification (`@google/genai`) returning structured `{ intent, confidence, language, reason }`.
   - Support English, Hindi, and Hinglish variations across the 5 intents: `price_request`, `link_request`, `question`, `praise`, `spam_abuse`.
   - Ensure fail-closed fallback (on API error/malformed JSON, do not classify as eligible auto-reply).
6. **Reply Guard (`src/modules/replyGuard.ts`)**
   - Enforce all 6 checks: eligible intent (`price_request` / `link_request`), comment age `<= 7 days`, KV comment idempotency (`processed:comment:<id>`), per-user cooldown (`replied:user:<media_id>:<user_id>`), blocklist check, and `DRY_RUN` flag.
7. **Benchmark & Unit Test Suite (`tests/`)**
   - Author `tests/fixtures/test-comments-30.json` with 30 realistic labeled comments (English, Hindi, Hinglish, praise, questions, spam/abuse).
   - Write `tests/commentClassifier.test.ts` verifying **`>= 25 / 30` accuracy** (and verify deterministic fallback behavior).
   - Write `tests/replyGuard.test.ts` covering duplicates, repeat user comments, `> 7 day` comments, blocked terms/users, and `praise`/`spam_abuse` rejections.

#### Learning Checkpoint (Before Phase 3)

- Ask Cursor/Antigravity to walk through `src/types.ts`, `commentClassifier.ts`, and `replyGuard.ts` line by line so you can explain how intent classification and duplicate prevention work.

#### Phase 2 Exit Gate

- All unit tests pass (`npm test`), and `commentClassifier` scores **`>= 25 / 30`** on the benchmark fixture.

---

### Phase 3: Live Comment-to-DM Integration & Cloudflare Deployment (Milestone 3 Completion)

**Objective:** Connect the Worker to live Meta/Instagram APIs, deploy to Cloudflare Workers on a 1-minute schedule, and prove a real comment triggers one compliant private reply.

#### Phase 3 Tasks

1. **Cloudflare KV & Secrets Setup**
   - Create KV namespaces: `npx wrangler kv namespace create "BOT_STATE"` (plus preview ID for dev) and update `wrangler.jsonc`.
   - Set secrets via Wrangler (never in `wrangler.jsonc`):
     - `npx wrangler secret put INSTAGRAM_ACCESS_TOKEN`
     - `npx wrangler secret put GEMINI_API_KEY`
2. **Implement `LiveInstagramClient` (`src/modules/instagramClient.ts`)**
   - Wire `listComments` to the verified Meta endpoint for `IG_MEDIA_ID`.
   - Wire `sendPrivateReply` using `recipient: { comment_id }` against the verified Meta messaging endpoint and handle HTTP/Graph API error codes cleanly.
3. **Worker Entrypoint & Health Route (`src/index.ts`)**
   - Implement `scheduled(controller, env, ctx)` to run the Phase 2 pipeline (`commentFetcher -> commentClassifier -> replyGuard -> instagramClient -> KV update`) with per-comment try/catch isolation and `health:last_run` summary persistence.
   - Implement `fetch(request, env)` with `GET /health` returning sanitized JSON status (`lastRunAt`, `lastCommentsFetched`, `lastRepliesSent`, `lastErrorSummary`).
4. **Safe Dry-Run Verification**
   - Deploy with `DRY_RUN="true"` (`npx wrangler deploy`) and set `IG_MEDIA_ID` to your published Reel.
   - Watch logs with `npx wrangler tail` and post a test comment (e.g., `"kitne ka hai?"`) from a test/secondary account.
   - Confirm logs show correct classification and `ALLOWED (dry run)` without sending an unexpected DM.
5. **Live Comment-to-DM Test & Evidence**
   - Set `DRY_RUN="false"`, redeploy, and test with real comments:
     - Eligible comment (`"PRICE"` or `"kitne ka hai?"`) -> sends **1 private reply** with approved price/link.
     - Repeat comment from same user or praise/spam comment -> **no extra private reply** sent.
   - Record a **screen recording** showing the real comment triggering the private reply.

#### Learning Checkpoint (Before Phase 4)

- Verify you can explain the difference between `recipient.comment_id` (7-day private reply) and `recipient.id` (24-hour DM), plus how Cloudflare KV stops duplicate replies across 1-minute Cron runs.

#### Phase 3 Exit Gate

- Worker deployed and healthy (`GET /health` returns 200).
- Screen recording captured showing a real comment triggering a single compliant private reply, with duplicate/ineligible comments skipped.

---

### Phase 4: Follow-Up QA, Human Handoff & Lead Capture (Milestone 4 Build)

**Objective:** Enable grounded Fact-Card follow-up answers in DMs, trigger human handoff for unknown questions, and persist leads into Google Sheets.

#### Phase 4 Tasks

1. **Google Sheets Apps Script Backend (`apps-script/Code.gs`)**
   - Write `doPost(e)` to parse incoming JSON, validate `token` against `PropertiesService.getScriptProperties().getProperty("SECRET_TOKEN")`, validate the `row` array, and call `sheet.appendRow(row)`.
   - Deploy as a Web App (`Execute as: Me`, `Who has access: Anyone`) and copy the `/exec` URL.
   - Store secrets in Cloudflare:
     - `npx wrangler secret put SHEETS_WEBHOOK_URL`
     - `npx wrangler secret put SHEETS_WEBHOOK_SECRET`
2. **Lead Logger (`src/modules/leadLogger.ts`)**
   - Format `LeadRecord` rows matching the 10-column `Leads` sheet schema (`timestamp_iso`, `source_type`, `external_id`, `user_id`, `username`, `intent`, `customer_text`, `bot_reply_summary`, `status`, `owner_notes`).
   - Send `POST` with `Content-Type: text/plain;charset=utf-8` to `SHEETS_WEBHOOK_URL`.
   - On network/HTTP failure, persist payload to `failed_lead:<external_id>` in KV and add a retry pass at the start/end of each `scheduled()` run.
   - Wire `leadLogger` into Flow A (comment pipeline) and Flow B (DM follow-up pipeline).
3. **Follow-Up Handler (`src/modules/followUpHandler.ts` & `src/prompts/followUpPrompt.ts`)**
   - Load `config/fact-card.json` as the sole factual source.
   - Check `handoff:user:<igsid>` in KV (if already handed off, log customer message and keep bot silent) and verify the **24-hour customer DM window**.
   - Prompt Gemini to output `{ canAnswer, confidence, answerText, topic }`, rejecting any answer not explicitly grounded in `fact-card.json`.
   - If `canAnswer === false` or `confidence !== "high"`, reply with `factCard.handoff_message`, write `handoff:user:<igsid>` to KV, and log status `needs_owner_followup` to Google Sheets.
4. **DM Ingestion Adapter (`src/index.ts` & `src/modules/instagramClient.ts`)**
   - Implement the verified DM ingestion route from Phase 0:
     - **Option A (Webhook):** Add `GET /webhook` challenge verification (`META_VERIFY_TOKEN`) and `POST /webhook` with `X-Hub-Signature-256` HMAC-SHA256 verification (`META_APP_SECRET`).
     - **Option B (Polling Fallback):** Poll recent conversations via `listRecentDmMessages` inside `scheduled()` and deduplicate via `processed:msg:<mid>` in KV.
5. **Offline & Live Integration Tests**
   - Add `tests/followUpHandler.test.ts`, `tests/leadLogger.test.ts`, and `tests/e2e-pipeline.test.ts` (known Fact Card question vs unknown question -> handoff + KV flag + failed-lead retry).
   - Deploy updated Worker (`npx wrangler deploy`) and run live tests with test enquiries covering:
     - Price/link comment -> private reply -> lead row
     - Known DM question (e.g., delivery/sizes/hours) -> Fact Card reply -> lead row
     - Unknown DM question (e.g., custom bulk discount / out-of-policy request) -> handoff reply + `needs_owner_followup` row
   - Accumulate **at least 10 lead rows** in the Google Sheet (combining real test interactions and documented test runs as permitted).

#### Phase 4 Exit Gate

- Automated unit & mock E2E tests pass.
- Live follow-up replies answer only from `config/fact-card.json`, unknown questions hand over to the owner, and Google Sheet shows **`>= 10` lead rows**.

---

### Phase 5: Owner Handover, End-to-End Demo & Final Sign-Off (Milestone 4 Completion)

**Objective:** Package the kit so another person can operate and maintain it, record the final demo, and verify every project acceptance criterion.

#### Phase 5 Tasks

1. **One-Page Shop Owner Handover (`doc/handover-guide.md`)**
   - Keep it concise (printable one-page format) covering:
     - What the kit does (Reel -> Comment Private Reply -> Fact-Card DM -> Leads Sheet).
     - How to update price, offer, link, or FAQs (`config/fact-card.json` + redeploy checklist).
     - How to read and update the Google Sheet `Leads` tab (`needs_owner_followup` filter + `owner_notes`).
     - How to check bot health (`GET /health` URL and what healthy vs error output looks like).
     - How to refresh the Instagram access token before expiry and update `INSTAGRAM_ACCESS_TOKEN` via `wrangler secret put`.
2. **End-to-End Demo Video (60–90 Seconds)**
   - Record a clear walkthrough demonstrating:
     - Reel / comment trigger (`comment -> private reply DM`)
     - Follow-up DM (`known Fact Card answer` and `unknown -> human handoff`)
     - Resulting rows appearing in the Google Sheet `Leads` tab
     - Brief view of `/health` or `wrangler tail` confirming live operation (masking any secrets/private customer data).
3. **Final Hygiene & Security Audit**
   - Verify no API keys, tokens, or personal `.dev.vars` files are tracked in Git (`git status` / `git diff`).
   - Confirm `DRY_RUN="false"` in production or documented cleanly for handover.
   - Verify no out-of-scope features (scraping, bulk unsolicited DMs, unapproved price claims) exist.

#### Phase 5 Exit Gate (Complete Project Acceptance Checklist)

Cross-check all 10 criteria from [problemstatement.md](problemstatement.md):

- [ ] Selected one real product and confirmed its actual price, offer, and details.
- [ ] Created three accurate ad images and a ~15-second voiceover.
- [ ] Published a 15-second watermark-free Reel with a `"Comment PRICE"` CTA.
- [ ] Captured 48-hour-or-later Insights and wrote three improvement ideas.
- [ ] Verified a real eligible comment triggers one private reply, while duplicate/ineligible comments do not.
- [ ] Verified `commentClassifier` scores `>= 25 / 30` on test comments.
- [ ] Verified follow-up replies use only approved Fact Card info, with human handoff when uncertain.
- [ ] Verified enquiries reach Google Sheets with `>= 10` lead rows as evidence.
- [ ] Recorded a 60–90 second end-to-end demo (`comment -> DM -> follow-up -> lead in Sheet`).
- [ ] Prepared one-page `doc/handover-guide.md` and can explain the code, configuration, and maintenance to another person.

---

## 3. Recommended Command Cheat Sheet (Reference)

```bash
# Local development & unit tests (Phase 2+)
npm test
npx wrangler dev

# KV & Secrets setup (Phase 3 & 4)
npx wrangler kv namespace create "BOT_STATE"
npx wrangler secret put INSTAGRAM_ACCESS_TOKEN
npx wrangler secret put GEMINI_API_KEY
npx wrangler secret put SHEETS_WEBHOOK_URL
npx wrangler secret put SHEETS_WEBHOOK_SECRET

# Deploy & live log inspection
npx wrangler deploy
npx wrangler tail
```
