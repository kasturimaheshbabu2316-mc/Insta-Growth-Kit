# System Architecture: Insta Growth Kit

> **Source Reference:** [problemstatement.md](problemstatement.md)  
> **Target Audience:** Beginner builder learning end-to-end AI + API product engineering with Cursor or Antigravity, and the shop owner who will operate the finished kit.

---

## 1. Architectural Overview & Design Principles

**Insta Growth Kit** is a low-cost, modular, end-to-end workflow that takes a single real product from phone photos to an Instagram Reel ad, automates compliant comment-to-DM replies in English, Hindi, and Hinglish, answers verified follow-up questions, hands off unknowns to the shop owner, and records leads in Google Sheets.

### Core Design Principles

1. **Separate Creative Production from Runtime Automation:** Image styling, voiceover generation, and Reel editing use existing phone-first and web creative tools. The codebase stays small and focused strictly on comment detection, intent classification, safety guardrails, follow-up handling, and lead capture.
2. **Serverless & Low-Cost by Default:** Runtime automation runs inside a single TypeScript **Cloudflare Worker** using a 1-minute Cron Trigger and Cloudflare KV state storage, paired with a **Google Apps Script** Web App for zero-infrastructure Google Sheets writes.
3. **Mock-First, Live-Verified:** Every core module (`commentClassifier`, `replyGuard`, `followUpHandler`, `leadLogger`) runs against local mocks and automated tests first, then swaps in the live Meta/Instagram client after verifying current API permissions and endpoints.
4. **Zero-Hallucination Grounding:** Prices, offers, and product facts come solely from an owner-approved **Shop Fact Card**. When a question falls outside the Fact Card or confidence is low, the bot explicitly hands over to the shop owner rather than guessing.
5. **Compliance & Safety Before Speed:** Every outbound message passes explicit Meta window checks (7-day comment private-reply window, 24-hour customer DM window), deduplication, and blocklist checks.

---

## 2. Two-Plane System Architecture

The system is intentionally split into two decoupled planes:

```mermaid
flowchart TD
    subgraph P1["Plane 1: Creative & Publishing (Human-in-the-Loop)"]
        A["3-5 Phone Product Photos"] --> B["Gemini App: Styled Ad Images"]
        B --> C["Canva: 9:16 & 1:1 Layouts + Approved Offer"]
        D["Google AI Studio: ~15s Voiceover"] --> E["Instagram Edits App: 15s Reel + CTA"]
        C --> E
        E --> F["Instagram Professional Account (Public Reel)"]
        F --> G["48h+ Instagram Insights Review"]
    end

    subgraph P2["Plane 2: Runtime Automation (Cloudflare Worker)"]
        CRON["Cloudflare Cron Trigger (Every 1 min)"] --> W["Worker Orchestrator (src/index.ts)"]
        WH["Optional HTTP: /health & /webhook"] --> W
        W --> CF["commentFetcher"]
        CF --> IG["instagramClient (Mock or Live Meta API)"]
        W --> CC["commentClassifier"]
        CC --> GEM["Gemini API (@google/genai)"]
        W --> RG["replyGuard"]
        RG <--> KV["Cloudflare KV (Dedup, Cursors, Handoffs)"]
        W --> FH["followUpHandler + Approved Fact Card"]
        FH --> GEM
        W --> LL["leadLogger"]
        LL --> GAS["Google Apps Script Web App"]
        GAS --> GS["Google Sheet (Leads Tab)"]
    end

    F -. "Reel Comments & Follow-Up DMs" .-> IG
    IG -. "One Private Reply / Grounded DM" .-> F
```

### Plane 1: Creative & Publishing Workflow (Milestones 1 & 2)

No custom software is built for this plane; assets are created manually with owner sign-off:

- **Input:** 3–5 unedited phone photos + owner-confirmed price, offer, and shop details.
- **Image Styling:** Gemini app generates three styled product images while preserving real packaging, logos, colors, and claims. Canva formats `9:16` (Reel/Story) and `1:1` (Feed) variants with approved offer text.
- **Voiceover & Reel:** Google AI Studio generates an approximately 15-second voiceover (selecting a currently supported voice model rather than hardcoding a fixed version string). Instagram Edits assembles a watermark-free 15-second Reel with a hook in the first 2 seconds and a `"Comment PRICE"` call to action.
- **Performance Loop:** Insights (views, watch time, shares, saves) are captured at `>= 48 hours` post-publish to inform 3 concrete creative improvements.

### Plane 2: Runtime Automation (Milestones 3 & 4)

A single TypeScript Cloudflare Worker orchestrates comment polling, AI classification, safety checks, follow-up QA, and lead logging.

---

## 3. Core Runtime Data Flows

### Flow A: Comment-to-Private-Reply Pipeline (1-Minute Cron Loop)

```mermaid
sequenceDiagram
    autonumber
    participant Cron as Cloudflare Cron (1 min)
    participant Worker as Worker Orchestrator
    participant IG as instagramClient
    participant KV as Cloudflare KV
    participant AI as commentClassifier (Gemini)
    participant Guard as replyGuard
    participant Sheet as leadLogger (Apps Script)

    Cron->>Worker: scheduled() tick
    Worker->>KV: Read polling cursor & config
    Worker->>IG: Fetch recent comments on Reel mediaId
    IG-->>Worker: List of comments (id, text, from, timestamp)
    Worker->>KV: Filter out already-processed comment IDs

    loop Up to MAX_COMMENTS_PER_RUN (e.g. 15)
        Worker->>AI: Classify comment (English / Hindi / Hinglish)
        AI-->>Worker: intent + confidence + reason
        Worker->>Guard: Check eligibility (intent, <=7d age, dedup, blocklist)

        alt Eligible (price_request or link_request)
            Guard-->>Worker: ALLOWED
            Worker->>IG: Send 1 private reply (recipient.comment_id)
            Worker->>KV: Save processed:comment:{id} & user cooldown key
            Worker->>Sheet: Append lead row (status: replied)
        else Ineligible (praise, spam_abuse, duplicate, >7d, blocked)
            Guard-->>Worker: BLOCKED (with reason)
            Worker->>KV: Save processed:comment:{id} (no reply sent)
            Note over Worker,Sheet: Log non-spam questions if configured; skip spam replies
        end
    end

    Worker->>KV: Update last_cron_run & health metadata
```

#### Key Behavioral Rules in Flow A

- **Intent Taxonomy:** Every new comment is classified into one of five classes:
  - `price_request` (e.g., `"PRICE"`, `"kitne ka hai?"`, `"rate?"`, `"how much"`)
  - `link_request` (e.g., `"LINK"`, `"link pls"`, `"kaha se order kare?"`)
  - `question` (e.g., `"COD available hai?"`, `"size M milega?"`)
  - `praise` (e.g., `"nice video"`, `"superb!"`)
  - `spam_abuse` (abusive terms, irrelevant promo links, bot spam)
- **Private Reply Trigger:** Only `price_request` and `link_request` trigger the automatic comment-to-DM private reply (sending the owner-approved price/offer or product link, plus a short prompt encouraging the customer to reply in DM if they have questions).
- **Handling Public Questions:** Public `question` comments are recorded in KV/Sheets (and optionally handled per shop preference once live permissions are confirmed), while avoiding noisy or ungrounded replies. `praise` and `spam_abuse` never trigger private replies.
- **Batch Cap per Cron Tick:** Process at most `MAX_COMMENTS_PER_RUN` (default `10–15`) unseen comments per minute so a sudden spike on a Reel stays safely inside Cloudflare Worker free-tier subrequest limits (`50` subrequests/invocation) and API rate limits. Remaining unseen comments are picked up on the next 1-minute tick.

---

### Flow B: Follow-Up DM Conversation & Human Handoff

Once a customer replies to the private reply (or sends a DM directly), Meta opens a **24-hour customer-initiated messaging window**.

```mermaid
sequenceDiagram
    autonumber
    participant User as Customer (Instagram DM)
    participant IG as Meta API / Webhook
    participant Worker as Worker (fetch /webhook or Cron poll)
    participant KV as Cloudflare KV
    participant QA as followUpHandler + Fact Card
    participant AI as Gemini API
    participant Sheet as leadLogger (Apps Script)

    User->>IG: Sends follow-up question in DM
    IG->>Worker: Incoming message event (or fetched via conversations API)
    Worker->>KV: Check handoff:user:{igsid} & processed:msg:{mid}

    alt Already handed off to shop owner
        Worker->>Sheet: Log additional customer message (status: owner_handling)
        Note over Worker: Bot stays silent so owner can reply manually
    else Active bot handling & within 24h window
        Worker->>QA: Evaluate against Shop Fact Card
        QA->>AI: Grounded QA prompt (strictly Fact Card only)
        AI-->>QA: { canAnswer, confidence, answerText, topic }

        alt canAnswer == true AND confidence == "high"
            Worker->>IG: Send grounded DM reply
            Worker->>KV: Mark processed:msg:{mid}
            Worker->>Sheet: Append/update lead (status: answered_faq)
        else Unknown, missing info, or low confidence
            Worker->>IG: Send safe handoff notice ("Owner will reply shortly")
            Worker->>KV: Set handoff:user:{igsid} = true (TTL 24h-72h)
            Worker->>Sheet: Log lead (status: needs_owner_followup)
        end
    end
```

#### Ingestion Options for Follow-Up DMs (Platform-Dependent)

Because Meta permissions and developer app setup can vary by account type, the architecture supports two clean ingress adapters behind the same `followUpHandler`:

1. **Webhook Push (`POST /webhook` on the Worker) — Recommended for Real-Time DMs:** Meta pushes incoming `messages` events directly to the Worker URL after `GET /webhook` hub verification and `X-Hub-Signature-256` HMAC validation.
2. **Scheduled Conversations Polling (Inside `scheduled()` Cron) — Simpler Setup Fallback:** If webhooks are deferred during early testing, the Worker polls recent threads via the Instagram conversations API within the same 1-minute cycle, tracking `last_seen_msg_id` in KV.

> **Platform Check Requirement:** Before live implementation, verify which messaging/webhook scopes (`instagram_manage_messages` vs `instagram_business_manage_messages`) and host (`graph.facebook.com` vs `graph.instagram.com`) are approved for the chosen Meta app login flow (Facebook Login vs Business Login for Instagram).

---

## 4. Repository & Module Structure

This layout aligns directly with the seven suggested learning modules in [problemstatement.md](problemstatement.md), keeping each file focused and easy to inspect with Cursor or Antigravity:

```text
insta-growth-kit/
├── doc/
│   ├── problemstatement.md
│   ├── architecture.md
│   └── handover-guide.md          # Milestone 4 one-page shop owner guide
├── config/
│   ├── fact-card.json             # Shop-approved product facts, price, link, FAQ
│   └── blocklist.json             # Blocked terms & blocked user handles/IDs
├── apps-script/
│   └── Code.gs                    # Google Sheets Web App doPost() handler
├── src/
│   ├── index.ts                   # Worker entry: scheduled() Cron + fetch() routes
│   ├── types.ts                   # Shared interfaces, Env bindings, domain schemas
│   ├── modules/
│   │   ├── commentFetcher.ts      # Fetches & filters unseen Reel comments
│   │   ├── commentClassifier.ts   # English/Hindi/Hinglish intent classifier
│   │   ├── replyGuard.ts          # 7-day, dedup, cooldown & blocklist guardrails
│   │   ├── instagramClient.ts     # IInstagramClient + Live & Mock implementations
│   │   ├── followUpHandler.ts     # Fact-card QA + 24h window + human handoff
│   │   └── leadLogger.ts          # Sends leads to Apps Script + retry fallback
│   └── prompts/
│       ├── classifierPrompt.ts    # System prompt + few-shot Hinglish examples
│       └── followUpPrompt.ts      # Strict Fact Card grounding instructions
├── tests/
│   ├── fixtures/
│   │   ├── test-comments-30.json  # Labeled 30-comment benchmark (EN/HI/Hinglish)
│   │   └── mock-dms.json          # Known FAQ vs unknown handoff test cases
│   ├── commentClassifier.test.ts
│   ├── replyGuard.test.ts
│   ├── followUpHandler.test.ts
│   ├── leadLogger.test.ts
│   └── e2e-pipeline.test.ts
├── wrangler.jsonc                 # Cloudflare Worker config, Cron & KV bindings
├── .dev.vars.example              # Local env template (never commit real secrets)
├── package.json
└── tsconfig.json
```

---

## 5. Module Specifications & Contracts

### 5.1 `commentFetcher.ts`

- **Responsibility:** Retrieve recent comments for the configured Reel (`IG_MEDIA_ID`), exclude comments posted by the shop's own Instagram account, and filter out `comment_id` values already recorded in KV.
- **Inputs:** `mediaId`, `IG_USER_ID`, `IInstagramClient`, `KVNamespace`, `maxBatchSize`.
- **Outputs:** `CommentItem[]` sorted oldest-first (FIFO) so earlier commenters are served first.
- **Key Edge Cases:** Empty comment list, pagination cursor limit, API timeout.

### 5.2 `commentClassifier.ts`

- **Responsibility:** Classify each comment into `price_request | link_request | question | praise | spam_abuse`, handling English, Hindi (Devanagari & Romanized), and Hinglish variations (e.g., `"kitne ka hai?"`, `"pp"`, `"link bhejo"`, `"rate kya hai"`, `"spam link"`).
- **Hybrid Classification Pipeline:**
  1. **Fast Deterministic Pre-Check (Zero AI Cost):**
     - Exact spam/blocklist URL patterns or known abuse keywords -> immediate `spam_abuse` (saves Gemini quota).
     - Optional exact CTA match (e.g., `"price"` / `"link"` single-word normalized match) -> fast path or still passed to LLM if ambiguous.
  2. **Gemini API Classification (`@google/genai`):**
     - Uses configurable fast text model (`GEMINI_MODEL`, e.g., `gemini-3.5-flash-lite` or `gemini-4-hydrogen` via `client.interactions.create`, or calibrated `gemini-decision-1` `choice` classification on `v1beta`).
     - Returns strict structured JSON: `{ intent, confidence, language, reason }`.
- **Fallback on AI Error:** If Gemini returns a transient error or malformed output, default safely to `question` / `needs_review` rather than sending an accidental private reply (`fail-closed` behavior).

### 5.3 `replyGuard.ts`

- **Responsibility:** Enforce all policy and anti-spam rules before any outbound message is dispatched.
- **Checks Performed (in order):**
  1. **Intent Check:** Is `intent` in the configured auto-reply set (`["price_request", "link_request"]`)?
  2. **Comment Window Check:** Is `(now - comment.timestamp) <= 7 days` (Meta private-reply rule)?
  3. **Comment Idempotency Check:** Does `processed:comment:<comment_id>` already exist in KV?
  4. **User Cooldown / Duplicate User Check:** Has `replied:user:<media_id>:<user_id>` already been set? Prevents replying 3 times if one user comments `"PRICE"` repeatedly.
  5. **Blocklist Check:** Does username/ID or comment text match `config/blocklist.json`?
  6. **Dry-Run Flag:** If `DRY_RUN=true`, log the intended reply without calling the Meta send endpoint.
- **Output:** `{ allowed: boolean, reason: string }`.

### 5.4 `instagramClient.ts`

- **Responsibility:** Encapsulate all Instagram API calls behind a clean `IInstagramClient` interface so tests and Milestone 3 local runs use `MockInstagramClient` with zero code changes in business logic.
- **Interface Methods:**
  - `listComments(mediaId: string): Promise<InstagramComment[]>`
  - `sendPrivateReply(commentId: string, text: string): Promise<SendResult>`
  - `listRecentDmMessages(igUserId: string): Promise<DirectMessage[]>` *(if polling DMs)*
  - `sendDirectMessage(igScopedUserId: string, text: string): Promise<SendResult>`
- **Live Adapter Implementation Notes:**
  - Private reply targets the messaging endpoint using `recipient: { comment_id }` so Meta binds the message to the 7-day private-reply window rather than rejecting it as an out-of-window DM (Error Code 10 / Subcode 2534022).
  - Standard follow-up replies use `recipient: { id: igScopedUserId }` inside the 24-hour customer reply window.
  - Host URL (`graph.instagram.com` vs `graph.facebook.com`) and API version are injected via environment variables (`META_GRAPH_BASE_URL`, `META_GRAPH_VERSION`) so platform adjustments require config changes only.

### 5.5 `factCard` (`config/fact-card.json`) & `followUpHandler.ts`

- **Responsibility:** Answer customer follow-up DMs strictly from the owner-approved **Fact Card**, verify the 24-hour response window, and trigger human handoff for anything uncertain.
- **`config/fact-card.json` Schema:**

```json
{
  "shop_name": "Example Local Shop",
  "product_name": "Product Name",
  "approved_price_inr": 499,
  "approved_offer": "Free delivery on orders above Rs 999 until Sunday",
  "product_link": "https://example.com/product",
  "variants_or_sizes": ["S", "M", "L"],
  "delivery_info": "Ships across India in 3-5 business days; COD available on select pincodes.",
  "store_hours": "10:00 AM - 8:00 PM IST, Mon-Sat",
  "location": "Shop address or city",
  "handoff_message": "Thanks for reaching out! I am checking this with the shop owner and they will reply to you shortly."
}
```

- **Confidence & Grounding Rule:**
  - The system prompt instructs Gemini: *"Answer using ONLY the provided Fact Card JSON. Do not invent discounts, delivery dates, warranties, or stock counts. If the answer is not explicitly stated in the Fact Card, set `canAnswer` to `false`."*
  - Any `canAnswer === false` or `confidence !== "high"` immediately returns `handoff_message`, writes `handoff:user:<igsid>` to KV (so the bot stops auto-replying to subsequent messages in that thread until cleared/expired), and logs `needs_owner_followup` to Google Sheets.

### 5.6 `leadLogger.ts` & `apps-script/Code.gs`

- **Responsibility:** Persist every meaningful enquiry (price/link comment triggers, FAQ answers, and human handoffs) to a Google Sheet.
- **Why Google Apps Script Web App:** Avoids Google Cloud IAM/service-account JWT signing in the Worker; the shop owner owns the Google Sheet directly and can view/edit rows immediately.
- **HTTP Contract (`Worker -> Apps Script`):**
  - Method: `POST` to `SHEETS_WEBHOOK_URL`
  - Content-Type: `text/plain;charset=utf-8` (avoids Apps Script redirect/CORS quirks while carrying a JSON string)
  - Payload:

```json
{
  "token": "<SHEETS_WEBHOOK_SECRET>",
  "row": [
    "2026-11-27T16:15:00.000Z",
    "comment",
    "comment_1798456123",
    "igsid_or_handle",
    "rahul_sharma",
    "price_request",
    "kitne ka hai?",
    "Sent approved price + link private reply",
    "replied",
    ""
  ]
}
```

- **Google Sheet Columns (`Leads` tab):**
  1. `timestamp_iso`
  2. `source_type` (`comment` | `dm`)
  3. `external_id` (`comment_id` or `message_id`)
  4. `user_id`
  5. `username`
  6. `intent`
  7. `customer_text`
  8. `bot_reply_summary`
  9. `status` (`replied` | `answered_faq` | `needs_owner_followup` | `ignored_ineligible`)
  10. `owner_notes` (manual column for the shop owner)
- **Failure Handling:** If the Google Apps Script request fails or times out, `leadLogger` stores the failed payload under `failed_lead:<external_id>` in Cloudflare KV so no lead is silently lost and the next Cron run (or manual replay) can retry it.

---

## 6. State, Configuration & Secrets Management

### 6.1 Cloudflare KV Key Schema (`BOT_STATE`)

| Key Pattern | Value | TTL | Purpose |
| --- | --- | --- | --- |
| `processed:comment:<comment_id>` | JSON `{ intent, action, ts }` | 30 days | Prevent re-classifying or double-replying to the same comment |
| `replied:user:<media_id>:<user_id>` | ISO timestamp | 30 days | Enforce 1 private reply per user per Reel |
| `processed:msg:<message_id>` | ISO timestamp | 14 days | Prevent duplicate follow-up DM processing |
| `handoff:user:<igsid>` | JSON `{ reason, ts }` | 72 hours | Pause bot auto-replies once handed over to shop owner |
| `failed_lead:<external_id>` | Lead payload JSON | 7 days | Retry buffer if Google Sheets Web App is temporarily unavailable |
| `health:last_run` | JSON status summary | None | Powers `GET /health` operational status check |

### 6.2 `wrangler.jsonc` & Environment Configuration

Non-secret configuration lives in `wrangler.jsonc` (`vars`), while all credentials live in Cloudflare Secrets (`npx wrangler secret put <KEY>`) for production and `.dev.vars` (gitignored) for local `wrangler dev`.

| Variable / Secret | Storage | Purpose |
| --- | --- | --- |
| `IG_MEDIA_ID` | `wrangler.jsonc` `[vars]` | Target Reel media ID to monitor |
| `IG_USER_ID` | `wrangler.jsonc` `[vars]` | Shop's Instagram professional account ID |
| `META_GRAPH_BASE_URL` | `wrangler.jsonc` `[vars]` | `https://graph.facebook.com` or `https://graph.instagram.com` (per verified auth flow) |
| `META_GRAPH_VERSION` | `wrangler.jsonc` `[vars]` | Verified Graph API version string |
| `GEMINI_MODEL` | `wrangler.jsonc` `[vars]` | Configurable Gemini model ID (avoiding hardcoded legacy versions) |
| `MAX_COMMENTS_PER_RUN` | `wrangler.jsonc` `[vars]` | Batch cap per 1-minute Cron run (default `10`) |
| `DRY_RUN` | `wrangler.jsonc` `[vars]` | `"true"` during safe smoke testing, `"false"` for live replies |
| `INSTAGRAM_ACCESS_TOKEN` | Wrangler Secret / `.dev.vars` | Long-lived Instagram API token (rotated before expiry) |
| `META_APP_SECRET` | Wrangler Secret / `.dev.vars` | Verifies webhook `X-Hub-Signature-256` (if webhook enabled) |
| `META_VERIFY_TOKEN` | Wrangler Secret / `.dev.vars` | Verifies webhook challenge on `GET /webhook` |
| `GEMINI_API_KEY` | Wrangler Secret / `.dev.vars` | Gemini API key for `@google/genai` |
| `SHEETS_WEBHOOK_URL` | Wrangler Secret / `.dev.vars` | Apps Script `/exec` URL |
| `SHEETS_WEBHOOK_SECRET` | Wrangler Secret / `.dev.vars` | Shared token checked in `Code.gs` (`PropertiesService`) |

---

## 7. Security, Privacy & Platform Compliance

1. **Meta Platform Rules:**
   - **7-Day Comment Window:** Never attempt private reply for comments older than 7 days.
   - **Single Private Reply:** Only 1 private reply per eligible comment (`comment_id` recipient).
   - **24-Hour DM Window:** Only send free-form follow-up DMs within 24 hours of the customer's most recent incoming DM.
   - **Zero Scraping / Zero Unsolicited Bulk DMs:** Only use official Meta API endpoints for comments/messages on the consented shop account.
2. **Webhook Signature Verification (if Webhook route is active):**
   - `POST /webhook` validates `X-Hub-Signature-256` using Web Crypto (`crypto.subtle.importKey` + HMAC-SHA256) against `META_APP_SECRET` before trusting any payload.
3. **Data Minimization:**
   - Do not ask for or store sensitive personal data (email, home address, payment details) inside automated logs unless required for owner follow-up.
   - Use test/sanitized data in screenshots and demo recordings, or obtain explicit permission before showcasing real customer handles.
4. **Credential Hygiene & Token Rotation:**
   - Never hardcode tokens in code, prompts, or `wrangler.jsonc`.
   - Document token expiry date and refresh steps in `doc/handover-guide.md` (long-lived Instagram tokens typically expire after 60 days; refresh before expiry and update via `wrangler secret put INSTAGRAM_ACCESS_TOKEN`).
5. **Commercial & Business Ethics:**
   - Obtain written permission from the shop owner before publishing Reels or enabling automation on their account, and include required paid/promotional disclosures.

---

## 8. Error Handling, Observability & Operations

- **Item-Level Isolation:** Errors on one comment (e.g., deleted comment, transient network failure) are caught per item, logged as structured JSON, and do not abort processing of remaining comments in the batch.
- **Health Endpoint (`GET /health`):**
  - Reads `health:last_run` from Cloudflare KV and returns HTTP `200` (or `503` if stale/errored) with:
    - `lastRunAt`
    - `lastCommentsFetched`
    - `lastRepliesSent`
    - `lastErrorSummary` (sanitized; never leaks tokens or PII)
    - `pendingFailedLeadsCount`
- **Live Debugging:** Use `npx wrangler tail` during live testing and Milestone 3/4 demos to inspect real-time Cron execution, classification outputs, and guardrail decisions.

---

## 9. Testing & Verification Architecture

Testing maps directly to the acceptance criteria in [problemstatement.md](problemstatement.md):

| Test Layer | Tooling | What Is Verified | Acceptance Gate |
| --- | --- | --- | --- |
| **Classifier Benchmark** | Test runner (e.g. Vitest) + `tests/fixtures/test-comments-30.json` | 30 realistic comments across English, Hindi, Hinglish, praise, questions, and spam/abuse | `>= 25 / 30` correct classifications |
| **Guardrail Unit Tests** | Unit tests on `replyGuard.ts` with in-memory KV mock | Duplicate `comment_id`, repeat commenter on same Reel, comment `> 7 days` old, blocked terms/users, `spam_abuse`/`praise` | Zero duplicate or out-of-window sends allowed |
| **Fact Card & Handoff Tests** | Unit tests on `followUpHandler.ts` | Fact-card FAQ answers accurately; unknown question triggers safe handoff and sets `handoff:user:<igsid>` | Zero invented prices/offers; unknown triggers handoff |
| **Mock E2E Pipeline** | `MockInstagramClient` + `DRY_RUN` / mock `fetch` | Full Cron tick from comment fetch -> classify -> guard -> private reply -> Apps Script payload | Repeatable offline proof before Meta setup |
| **Live Integration Proof** | Real test Reel + live Worker + Google Sheet | Real comment triggers private reply; follow-up DM -> Fact Card / handoff -> Google Sheet row | Screen recording + `>= 10` lead rows in Sheet + 60–90s demo |

---

## 10. Phased Build & Verification Roadmap

Follow the milestone sequence in [problemstatement.md](problemstatement.md), verifying each layer before connecting the next:

1. **Phase 0 — Platform Pre-Flight Check (Before Live Code):**
   - Confirm eligible public Instagram Professional Account and Meta Developer App setup.
   - Verify currently applicable Meta permissions, authentication flow (Instagram Login vs Facebook Login), host URL, private-reply endpoint, 7-day/24-hour rules, and rate limits.
   - Provision Gemini API key and Google Sheet + Apps Script Web App (`Code.gs`).
2. **Phase 1 — Creative & Reel Proof (Milestones 1 & 2):**
   - Produce 3 accurate ad images, owner-approved price/offer overlay, and ~15s voiceover.
   - Publish 15s Reel with `"Comment PRICE"` CTA; capture `>= 48h` Insights and 3 improvement notes.
3. **Phase 2 — Core Worker Logic & Offline Tests (Milestone 3 Foundation):**
   - Scaffold Worker project (`wrangler.jsonc`, `src/types.ts`, `config/fact-card.json`).
   - Implement `commentClassifier`, `replyGuard`, `followUpHandler`, `leadLogger`, and `MockInstagramClient`.
   - Pass `>= 25 / 30` classifier benchmark and all unit tests locally.
4. **Phase 3 — Live Integrations & Deployment (Milestones 3 & 4):**
   - Implement `LiveInstagramClient` against verified Meta endpoints; test first with `DRY_RUN="true"`.
   - Configure Wrangler Secrets and KV namespace (`BOT_STATE`), deploy with `npx wrangler deploy`, and verify `/health` + `wrangler tail`.
   - Record real comment-to-DM proof, run follow-up QA + handoff checks, and verify `>= 10` lead rows in Google Sheets.
5. **Phase 4 — Handover & Documentation (Milestone 4 Completion):**
   - Write one-page `doc/handover-guide.md` covering how to edit `fact-card.json` (price/offer), inspect the Leads sheet, check `/health`, and refresh Instagram tokens before expiry.
   - Record the 60–90 second end-to-end demo.

---

## 11. Explicit Scope Boundaries

Consistent with Section 9 of [problemstatement.md](problemstatement.md), this architecture explicitly **excludes**:

- Full e-commerce storefront, shopping cart, or payment gateway integration
- Multi-tenant SaaS admin dashboard or full CRM platform
- Custom image or video editor software
- Unsolicited bulk DM campaigns, comment/follower scraping, or bypassing Meta platform windows/permissions
