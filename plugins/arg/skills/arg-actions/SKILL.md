---
name: arg-actions
version: "1.9.2"
description: Run Arg's built-in actions - operations that generate or transform workspace files and data (image/video/3D/audio/music generation and editing, image crop/resize/recolor, transcription, web screenshot, web/social scraping, html→pdf/image, stock data, connected-service calls). Load when a task is better done by an Arg action than by hand - e.g. "generate an image", "make a video", "transcribe this audio", "screenshot a page", "convert html to pdf". Driven by four tools - search_actions, describe_action, run_action, list_runs.
allowed-tools: search_actions, describe_action, run_action, list_runs
---

# Arg actions

An **action** is an operation Arg runs for you and saves straight into the workspace: media generation and editing (image, video, 3D, audio, music, speech), image crop/resize/recolor, transcription, web screenshot, web/social scraping (`web_scrape` wraps curated scrapers for Instagram, LinkedIn — no cookies, X/Twitter, YouTube, Trustpilot/G2/Glassdoor reviews, Similarweb, and general site crawling; the Instagram reel scraper can return native reel transcripts), `html`→`pdf`/`image`, stock data, and calls to connected services (GitHub, Jira, …). You don't build actions — you find the right one and run it. The result is a normal workspace file you can read, open, embed, or edit.

Prefer an action over doing it by hand whenever one fits — generating or editing media, transcribing audio/video, screenshotting or scraping a page, converting a document. Arg does the work and writes the result for you.

> Load `arg-files` first. On the `arg` CLI, use `arg action ...` instead — same actions.

## The four tools (use in this order)

| Tool              | What it does                                                                                  |
| ----------------- | --------------------------------------------------------------------------------------------- |
| `search_actions`  | Find actions by keyword or category. **Start here.**                                          |
| `describe_action` | Look at ONE action's inputs, and list the choices for any field you must pick (like `model`). |
| `run_action`      | Run one by id with its `input`. Waits for long jobs and reports progress in the tool UI.      |
| `list_runs`       | Check past or in-flight runs - status, progress, output file.                                 |

**Flow:** `search_actions` → `describe_action` (when you need a field's choices or the exact inputs) → `run_action`. Use `list_runs` to inspect durable queued/async runs or recover an interrupted run. A succeeded sync read returns its output inline; its `run_id` may identify only the audit event and need not resolve through `list_runs`.

### 1. Find it — `search_actions`

```
search_actions({ query: "generate image" })
search_actions({ category: "video" })   // image | video | audio | 3d | document | web | data | integration | file
search_actions({ provider: "slack" })   // every action for one connected service, with schemas
```

Action ids read **`category_verb`** — `image_generate`, `video_generate`, `transcribe_audio`, `html_to_pdf`, `screenshot_webpage` (a guess like `generate_image` is wrong, though a bad id suggests the right one). **Search rather than relying on memory** for ids or which models exist.

### 2. Check inputs — `describe_action`

```
describe_action({ action_id: "image_generate" })                      // the inputs it takes
describe_action({ action_id: "image_generate", field: "model" })      // the model choices
describe_action({ action_id: "image_generate", field: "model", value: "<id from the list>" })  // that model's extra settings
```

Most inputs are plain — `source_path`, `output_path`, `prompt`, sizes. Some fields (like `model`) have a **list of choices you ask for** instead of guessing:

- See the choices with `describe_action(action_id, "model")`, then a chosen value's extra settings with `describe_action(action_id, "model", <id>)`.
- **Never invent a `model` id** — pick one from the list, or omit `model` to use the default.
- Put any extra settings where `describe_action` tells you to.

### 3. Run it — `run_action`

```
run_action({
  action_id: "image_generate",
  input: { prompt: "a red bicycle on a beach at sunset", output_path: "/images/bike.png" }
})
```

- `input` matches what `describe_action` showed. File actions usually take a `source_path` (input file) and/or `output_path` (often defaults next to the source if omitted).
- Successful runs return `{ status: "succeeded", output }` - `output.output_path` is the saved file. Open it like any workspace file.
- Do not poll an already-succeeded sync read. Its `run_id` can be audit-only and `list_runs` may not find it; use the inline `output`.
- **Long/provider-backed jobs** (e.g. `image_generate`, `image_edit`, `image_upscale`, `vectorize_image`, `video_generate`, `three_d_generate`) stay in the `run_action` tool call and report progress until they finish.
- If the wait limit returns a queued/running `run_id`, check that run with `list_runs`. Inside `run_code`, `run_action` stops waiting shortly before the script's own timeout, so a long render returns its `run_id` early: have the script return that id, then check it with `list_runs` in a later call. After an interrupted call with no result, list running runs to recover the in-flight work. Do not start it again, especially for paid provider work.
- Inside `run_code`, `await tools.run_action(...)` returns the parsed result, so read `r.output` directly. `tools.list_runs({})` returns an array of runs and `tools.list_runs({ run_id })` one run object (a failed run is an object with `status: "failed"` and `error`). A refusal or unknown id comes back as an `Error: ...` string. Passed back into another tool, a result travels as its JSON text.
- **Write actions need workspace write access** — a read-only session can't run them.

### 4. Inspect or recover runs - `list_runs`

```
list_runs({ run_id: "<id returned at the wait limit>" })   // one run: status + progress + output
list_runs({ status: "running" })                // everything in flight
```

Use the returned status and progress to recover work after an interrupted tool call. A succeeded run's file is at `output.output_path`; a failed run includes `error`.

## From sandbox or `.server` code - `arg-action`

`.server` is deprecated and being retired. Inside an Arg chat's own sandbox, the helper also works from `run_bash`; over MCP, use the four Action tools (see the caveat below).

The same actions are callable from inside `run_bash` when you'd rather script them than use the tools - e.g. running an action in a loop over many files. A preinstalled helper reads the workspace + token the environment injects:

```
arg-action catalog "generate image"        # find actions (with input schemas)
arg-action schema image_generate           # one action's input and output schemas
arg-action run image_generate '{"prompt":"a red bike","output_path":"/images/bike.png"}'
arg-action get <run_id>                     # inspect one queued/running run
arg-action wait <run_id>                    # wait up to 75s for terminal output
```

`run` prints the JSON result (`output.output_path` is the saved file; long jobs return `{ "runId", "status": "queued" }`). Pass that `runId` to `wait` rather than starting the paid action again; `wait` prints the durable run record with progress/output, exits non-zero for failed or canceled runs, and accepts an optional timeout in seconds. Use `get` for one non-blocking status read. Both commands are owner- and workspace-scoped. The helper runs against the current workspace at the session's permission - a read-only session can't run write actions. For interactive one-offs, the four tools above are simpler; reach for `arg-action` when you're already in a script. The helper works in a chat's own sandbox only: over MCP, `run_bash` lands in a container every workspace member shares, so it carries no token and `arg-action` reports `ARG_ACTION_TOKEN not set` - call `run_action` instead.

A `.server` backend must opt in with an explicit top-level allowlist, for example `"actions": ["file_read", "text_generate"]`. Only those registered Actions whose backend is not `integration` are visible or runnable. Action-enabled files do not auto-launch: the user must launch them after reviewing the declared authority. The long-running process receives `ARG_API_URL`, `ARG_WORKSPACE_ID`, and `ARG_ACTION_TOKEN`, so it can use `arg-action` directly or call `/api/actions-exec/*` with the token. Never print, persist, return, or copy the token into source. The token stops working when the tunnel stops, the launching principal is deactivated, or that principal loses workspace-wide write access. Because tunnel URLs are public and collaborators can change live workspace code, declare the smallest Action set the backend needs.

Hosted-site server code can call the same endpoint directly using its incoming `X-Arg-Api-Url` and `X-Arg-Action-Token` headers.

## From an in-app HTML, TSX or JSX preview

Use the host-provided SDK in a module. The viewer must grant Actions for the current source session. Importing the SDK does not grant permission. See https://developers.arg.ai/guides/sdk/actions for the current Action API and host availability.

```ts
import { actions } from "@arg-ai/sdk";

const catalog = await actions.list({ query: "generate image" });
const { inputSchema } = await actions.schema(catalog[0].id);
const run = await actions.run(catalog[0].id, { prompt: "a red bicycle" });
if (run.status === "queued" || run.status === "running") {
  console.log(await actions.getRun(run.runId));
}
```

Use `list`, `schema`, and `describe` to inspect current registry contracts. Give each billable or mutating call a stable `idempotencyKey` before retrying.

## What you can run (search_actions is authoritative)

A sampling — there are more:

- **image** — One action per line, alphabetical - add a new one on its own line:
  - `html_to_image` (render HTML → png/jpeg/webp)
  - `image_blank`
  - `image_crop`
  - `image_edit`
  - `image_generate`
  - `image_metadata`
  - `image_recolor`
  - `image_resize`
  - `image_upscale`
  - `vectorize_image`

  Crop, resize and recolor refuse images above 6 MP (a 12 MP phone photo included); edit those with Pillow in `run_bash`.

- **video / 3d / audio** — One action per line, alphabetical - add a new one on its own line:
  - `enhance_audio` (clean up recorded speech: `fal-ai/deepfilternet3` removes background noise from an audio file, `fal-ai/elevenlabs/audio-isolation` isolates the voice from music/noise/room echo and also accepts a video; output is the same length as the input)
  - `gemini_flash_lite_tts_generate` (fast Gemini 3.8 Flash-Lite speech, WAV)
  - `gemini_flash_tts_generate` (expressive Gemini 3.8 Flash speech, WAV)
  - `music_generate`
  - `podcast_generate` (NotebookLM-style audio overview: `{topic?, source_paths?, source_text?, format?: conversation|monologue, length?: short|default|long, instructions?, language?}` - an Arg model writes a two-host script grounded in the sources and ElevenLabs Eleven v4 voices it; saves an mp3 under `/podcasts/` and returns the `transcript`)
  - `sound_effect_generate` (text→sound effect)
  - `three_d_generate`
  - `transcribe_audio`
  - `tts_generate` (general text→speech: defaults to ElevenLabs MP3; set `model_id` to `gemini-3.8-flash-tts` or `gemini-3.8-flash-lite-tts` for Gemini WAV)
  - `video_generate` (text/image/video→video; also drives audio-driven avatar / lip-sync models like Kling AI Avatar - pass the portrait as `source_path` and the voice track as `audio_path`)
  - `video_to_audio`

  For "make me a podcast / audio overview" requests, call `podcast_generate` with the relevant workspace files as `source_paths` (convert PDFs and other binaries to markdown first) and the user's angle as `topic` - do not hand-write a dialogue script and voice it yourself. Offer to save the returned `transcript` next to the episode.

  For Gemini, pass verbatim `text`, optional `voice` (defaults to Kore) and optional `style`; do not pass an ElevenLabs voice id or output format. Use a `.wav` output path.

- **file** — One action per line, alphabetical - add a new one on its own line:
  - `unzip_file` (`{source_path, output_folder?}` extracts a workspace `.zip` into a folder, returning `files: [{path, size}]` for a `loop` to fan out over - rejects a malicious entry that tries to write outside the output folder)
  - `zip_files` (`{source_paths, output_path}` bundles several workspace files into one `.zip`; two sources with the same filename are rejected rather than one silently overwriting the other)

- **web / data / document** — One action per line, alphabetical - add a new one on its own line:
  - `ad_search` / `advertiser_search` / `ad_creatives` (the public Meta, TikTok and Google ad libraries - what ads a brand is running, and saving an ad's image/video creatives into the workspace; public ad transparency data, not your own ad accounts)
  - `aeo_mentions` / `aeo_answers` / `aeo_live_answers` (how often a brand or domain is mentioned in AI assistant answers and which sources they cite, what ChatGPT, Perplexity, Gemini and Claude answer when asked directly, and the answer a person actually sees in the ChatGPT, Gemini and Google AI Mode apps with its cited pages, named brands and searches - public search and answer-engine data, not your own Search Console or Analytics)
  - `automation_state_claim_new` (`{namespace, items, key_path?}` is cross-run dedupe in one step: it atomically claims each item's id and returns only the items no earlier or overlapping run claimed, as `{new_items, new_keys, seen_keys, new_count, seen_count, skipped_count}` - wire a fetch or filter node's `items` straight in instead of looping `automation_state_set` mode `if_absent`; up to 500 items, ids are strings or numbers, items without one are skipped, and a claim stays even if a later step fails, so release it with `automation_state_set` mode `delete`)
  - `automation_state_get` (`{namespace, key}` reads a value the workspace's durable automation memory kept from an earlier run - a cursor, a last-seen id - as `{found, value, updated_at}`; a never-set key is `found: false`, not an error, and the action stays readable on a read-only turn)
  - `automation_state_list` (`{namespace, key_prefix?, updated_before?, cursor?}` lists what a memory namespace holds as `{entries: [{key, value, updated_at}], next_cursor}` - pass `updated_before` to find stale dedupe entries and forget them with `automation_state_set` mode `delete`; a page scans a bounded slice, so it can be empty while `next_cursor` is set, keep paging until it is null; readable on a read-only turn)
  - `automation_state_set` (`{namespace, key, value, mode?}` remembers a JSON value of up to 32KB across runs - `set` overwrites, `if_absent` is an atomic claim that returns `applied: false` plus `existing_value` when another run already took the key, so call it once per item id to dedupe, and `delete` forgets the key)
  - `date_time` (date arithmetic with no network or file access — `add` offsets an ISO-8601 instant by a signed amount/unit including calendar-correct months/years, `diff` compares two instants across seconds through days, `format` breaks an instant into timezone-local date/time/weekday fields; there is no `{{ now }}` or date math in template expressions, so use this instead of a `code` node to compute a `delay` node's `until` value or how long a record has been open)
  - `extract_webpage_data`
  - `get_stock_data`
  - `html_to_pdf`
  - `jev_decide` asks Jev, a calibrated decision model, typed questions about text or JSON in one fast pass - pick one of a set of options, rate against ordered levels, or answer yes/no - each with a probability per option and a `confidence` to gate on. It writes no text, needs no connection and bills AI credits; the `jev_*` integration actions are the same model on a connected TypeSafe key.
  - `pdf_split` (split a workspace PDF into separate PDF files by page — one per page by default, grouped by `pages_per_file`, or by explicit `ranges` — returning a `files` array a `loop` node or a `run_action` fan-out can process one at a time)
  - `screenshot_webpage`
  - `seo_serp` / `seo_keywords` / `seo_backlinks` / `seo_domain` (what ranks for a keyword on Google, Bing and Yahoo; search volume, CPC, competition and up to four years of history for keywords; the public backlink graph and authority of a domain; a domain's estimated search traffic, ranked keywords, top pages, competitors and the keywords a competitor ranks for that it does not)
  - `social_search` / `social_profile` (public posts, accounts and engagement across Instagram, TikTok, YouTube, X, LinkedIn, Facebook, Reddit and Threads - by keyword, hashtag, or the account whose posts you want; public social data, not your own accounts, feeds or inboxes)
  - `text_chunk` (split a long string into ordered `chunks` of at most `max_chars`, breaking at paragraph, line, sentence or word boundaries with optional `overlap_chars` — wire a `loop` over `{{ node.output.chunks }}` to summarize or extract from a transcript or document too long for one `run-llm` call, with no `code` node)
  - `validate_json_schema` (check a value against a JSON Schema and get back `valid` plus a `path`-qualified error list — branch an `if` on `{{ node.output.valid }}` before an irreversible write off a webhook payload, an HTTP response, or an LLM's JSON instead of discovering the shape is wrong three nodes downstream; supports `type`/`enum`/`const`/`required`/`properties`/`items`/`minItems`/`maxItems`/`uniqueItems`/`minLength`/`maxLength`/`pattern`/`minimum`/`maximum`/`multipleOf`/`format`/`anyOf`; set `fail_on_invalid: true` to throw instead of branching)
  - `web_fetch` (the full browser surface: `format` of `markdown` / `html` / `links` / `scrape` / `pdf` / `crawl`)
  - `web_scrape` (curated Apify scrapers — Instagram, LinkedIn, X, YouTube, G2, Trustpilot, …)
  - `web_to_markdown` (one-shot page → Markdown)
- **integration** — calls to connected services where a connection is set up. Google products use separate connections; Google Meet is coming soon. Each action takes a `connection` input - use `describe_action(action_id, "connection")` to list the ones available. One provider per line, alphabetical - add a new one on its own line:
  - Airtable (list bases, get a base's exact table/field/view schema, query records with filter, sort and field selection, get/create/update records, upsert a record on merge fields so a sync never duplicates, delete a record idempotently, delete up to 10 records per call, `airtable_batch_update_records` to write back up to 10 rows by id per call)
  - Ashby (recruiting - read the hiring pipeline, search candidates, move an application to another interview stage, note a candidate, list a candidate's notes before noting)
  - Avoma (meeting intelligence - list recorded meetings by date/attendee/CRM record, read a transcript, the AI notes, and per-meeting insights)
  - Confluence (list pages in a space, get/create/update a page, and `confluence_list_page_versions` to detect that a page was edited since a stored version number, `confluence_list_page_children` to walk a page tree one level at a time, `confluence_delete_page` to trash a page, safe to re-run, `confluence_list_spaces` to discover spaces and their keys)
  - Databricks (ask a curated Genie space a question in plain English and get its answer, the SQL it ran and the rows - prefer it to raw SQL when a space covers the question; run SQL on a warehouse, browse Unity Catalog, run and check jobs)
  - Discord (bot token - send a channel message, list recent messages, list servers and channels to discover ids, add/remove a reaction as a completion marker, start a thread on a message, `discord_get_guild_member` to read a member's roles as an approver guard, `discord_set_member_role` to grant or revoke a role once approved, `discord_list_active_threads` to find a thread a loop already opened before creating another)
  - DocuSign (e-signature - get an envelope's status, list its audit trail of viewed/signed events, list its recipients' signing status, list envelopes by status change, resend a reminder to unsigned recipients, void an unsigned envelope)
  - Employment Hero (HR - list organisations, list or search employees and read one's record, list leave requests and leave balances, leave categories, teams and timesheet entries)
  - Exa (web search plus clean page extraction, and async agent runs for deep research)
  - Figma (read a file's document tree, comments and version history - a new version id is the change signal - post a comment - as a reply or pinned to a node - delete one, list a project's files with last-modified times, list a team's projects to find project ids, and render nodes to PNG/JPG/SVG/PDF)
  - Firecrawl (scrape a page, map a site, search with the hits scraped, crawl a domain)
  - Firmable (ANZ company/people data)
  - GitHub
  - GitLab (create/update/list issues, list merge requests, read one with its merge readiness, update one (close, label, mark ready) or merge one, list, create, read, retry and cancel pipelines, comment on or list comments of an issue or merge request - GitLab.com only)
  - Gmail (messages, threads, drafts, labels - mark a message read or archive it with `gmail_modify_message` so a triage loop never sees it twice, and make sure a triage label exists with `gmail_create_label` - and Google Contacts)
  - Gong (what was said on sales calls - briefs, key points, trackers, transcripts)
  - Google Calendar
  - Google Drive (the complete Docs, Sheets, Slides, and Drive REST catalogs, plus convenience actions such as `google_append_sheet_row` and `google_update_sheet_range`)
  - Google Keep
  - HubSpot (read across the CRM - contacts, companies, deals, tickets, the associations between them, record owners, deal and ticket pipelines with their stage ids, and property definitions - and write it: create/update contacts, companies, deals and tickets, associate and dissociate records, merge duplicates with `hubspot_merge_crm_objects`, archive records, add notes and create tasks; marketing events and their attendance, such as webinars, are read through `hubspot_api_request`)
  - Jev (TypeSafe AI's decision model - pick one option, rate against a rubric, or answer yes/no as a probability, with a confidence to gate on; ask many questions about one piece of content in a single call)
  - Jira (create/get/search issues, add a comment, log time with `jira_add_worklog` and read an issue's logged entries back with `jira_list_worklogs`, delete one with `jira_delete_worklog`, link two issues (Blocks, Duplicate, Relates) idempotently with `jira_link_issues` and read an issue's links plus its open blockers back with `jira_list_issue_links`, discover the site's link type names with `jira_list_issue_link_types`, rewrite one in place with `jira_update_comment`, remove one with `jira_delete_comment`, read an issue's comments with `jira_list_comments`, read an issue's field-change history with `jira_get_issue_changelog`, look up a user's accountId by name or email with `jira_find_users`, list project keys with `jira_list_projects`, read a project's status names and which count as done with `jira_list_project_statuses`, list a project's components with `jira_list_project_components` and set them on create/update, list a project's release versions (released, overdue, release date) with `jira_list_project_versions`, remove a link idempotently with `jira_unlink_issues`, update an issue's summary/description/priority/assignee/due date/labels, move an issue to another status by name with `jira_transition_issue`)
  - Linear (issues, a full single-issue read with description, labels and comments, and comments, plus lookups for workflow states, users and labels to resolve state_id/assignee_id/label ids; update_issue adds or removes labels and sets project and due date)
  - Microsoft (mail, calendar - including moving and deleting events - OneDrive, and `microsoft_search_users` to find people in a work or school organization by name or email)
  - Microsoft Entra Directory (users with job title/department/manager, groups, group members, and a user's group memberships - a separate connection that needs a Microsoft admin's consent)
  - Microsoft Teams (chat messages/search and Outlook Contacts)
  - Monday.com (boards, items and column values, posting an update with `monday_create_update`, removing one with `monday_delete_update`, and reading an item's updates and replies with `monday_list_updates`, with a `since` timestamp to answer each comment once, retiring a finished item with `monday_archive_item`, adding a checklist line under an item with `monday_create_subitem`, advancing it to another group with `monday_move_item_to_group`, finding a board's group ids with `monday_list_groups`, and resolving an email or name to the user id a people column needs with `monday_list_board_members`)
  - Notion
  - Parallel (objective-driven web search and extraction, plus async research/enrichment task runs)
  - PostHog (run a HogQL analytics query, create, get or list feature flags, turn a flag on/off or change its rollout percentage)
  - Resend (send one email or a batch, check what happened to it, `resend_cancel_email` / `resend_reschedule_email` to withdraw or snooze a scheduled send, `resend_list_emails` to sweep sent emails by `last_event` such as bounced, `resend_get_broadcast` to read a broadcast's draft/queued/sent status, `resend_list_broadcasts` to find a campaign's existing draft by name before creating another, `resend_get_contact` to read one contact's `unsubscribed` status, `resend_delete_contact` to erase one by id or email (safe to re-run), manage contacts and broadcasts)
  - Salesforce (SOQL query with a cursor, get/create/update a record, and `salesforce_upsert_record` to create-or-update by an External ID field without duplicates, and `salesforce_get_deleted_records` to read Recycle Bin deletions since a cursor, and `salesforce_get_limits` to read the remaining API budget before a big sweep, and `salesforce_get_updated_records` to list ids created or changed since a cursor, and `salesforce_delete_record` to delete by id, safe to re-run)
  - SendGrid (send transactional email, manage marketing contacts, `sendgrid_delete_contacts` to remove them by email or id, read delivery statistics)
  - Slack (channels, DMs, messages, workspace members, message reactions, and resolving channel/member references to names and links)
  - Smartlead (cold outreach - campaign analytics, leads, lead conversations, replying on the thread, pausing one lead, and resuming it with an optional snooze delay)
  - Stripe (payments - get a charge, get a customer, find customers by email, update a customer's metadata as a per-customer note that survives between runs, list charges with a cursor, list invoices to sweep open or uncollectible ones, get one invoice to check whether it is now paid, get one dispute to re-check its status and evidence deadline, get one payment intent to check whether a retried checkout succeeded, get one payout to await `paid` or `failed` with the bank failure reason, get one subscription with its metadata, create a refund, list refunds to check a charge was not already refunded, list subscriptions to sweep past_due, trialing or cancelling ones, update a subscription to schedule or take back a cancel-at-period-end and stamp metadata, void a stale open invoice, `stripe_mark_invoice_uncollectible` to write off an open invoice once dunning gives up (a later payment still works, unlike a void), cancel a subscription immediately once dunning is exhausted, read the account balance per currency as a guard before refunding, `stripe_list_balance_transactions` to reconcile the ledger since a cursor or per payout with fees and net, `stripe_list_checkout_sessions` to sweep expired (abandoned) checkouts with the buyer email, `stripe_list_payouts` to catch a failed bank payout and why)
  - Telegram (send a bot message to a chat, group, or channel, and edit one it already sent to keep a status message current, and `telegram_get_chat_member` to check a user's admin/member standing before acting on their message)
  - treg (a gateway to thousands of third-party API endpoints - search its catalogue, then call an endpoint by id)
  - Twilio
  - Vapi
  - Zendesk (support tickets - create a ticket, find tickets by search query, look up a user's id by email or name with `zendesk_search_users`, upsert a customer by email with `zendesk_create_or_update_user`, find a queue's group id with `zendesk_list_groups`, find a company's organization id by name with `zendesk_search_organizations`, read one back with its comment thread, read its change history (who reassigned or escalated it) with `zendesk_list_ticket_audits`, add a reply/internal note, change status/priority/assignee/group, add or remove individual tags)
  - Zoom (meetings - list, create, reschedule and delete meetings, list cloud recordings, read a meeting's transcript as text, its AI Companion summary, and who attended)

### Acting on a connected service

Integrations are not automation-only: whatever the user has connected, you can run here.

Apps discover the current viewer's accounts with `integration_connections_list`. It takes an
optional `provider`, `owned_only` (default false), `limit` (1-100, default 50), and `offset`
(default 0). The output is `{ connections, next_offset }`; each connection has `id`, `provider`,
`label`, `display_name`, `external_account_id`, `is_owner`, `access_mode`, and `granted_scopes`.
It includes the viewer's own accounts, accounts shared with them, and accounts open to the
workspace's organization. No credentials are returned. A provider filter also includes
historical connection providers that service accepts, such as `google` for `google_drive`.
Continue with `next_offset` until it is null, even if a page is empty after access filtering.
This is a sync read: consume `output` directly. Access is checked again on execution; listed
scopes describe the stored grant and do not guarantee every provider operation will succeed.

```ts
const run = await actions.run("integration_connections_list", {
  provider: "github",
  owned_only: true,
});
if (run.status === "succeeded") {
  // Show the returned accounts in a picker, then pass the selected id as connection.
  console.log(run.output);
}
```

Use the same `@arg-ai/sdk` import in HTML modules. Discover accounts separately for each
viewer; never bake the app author's connection id into shared source or workspace data.
When several accounts are available, let the viewer choose. `owned_only: true` selects accounts
usable by generic API request actions under their ownership rule; dedicated actions also
accept shared connections. No organization or bound integration user returns an empty list.

### MCP connector tools in apps

A user's MCP connectors (the "External tools" in your prompt) are Actions inside an app. Each
tool's Action id is the same key you call it by, `mcp__<connector>__<tool>`, so an HTML or React
dashboard can pull live data from any connector the viewer has switched on for the workspace:

```ts
import { actions } from "@arg-ai/sdk";

await actions.ready;
// Only the viewer's own (or shared-with-them) connectors switched on here are listed.
const tools = await actions.list({ backend: "mcp", includeSchema: true });

const run = await actions.run("mcp__linear__list_issues", { assignee: "me", limit: 20 });
// output: { data, text, content }. data is structuredContent, else the text parsed as JSON, else null.
const issues = run.output.data;
```

- It runs as the person viewing the app, through their account - not the author's. Someone
  without that connector gets a `not_found` error, so render an empty state that says which
  connector to connect rather than failing silently.
- Each call needs workspace write access and the **Allow Actions** grant, because MCP has no
  reliable read/write marking and every tool is treated as able to change something.
- A tool that reports an error, or a connector that needs reconnecting, rejects the call
  (`upstream_failed`) instead of returning it as data.
- `runBatch` mixes connector tools with other Actions and loads the connector list once, so use
  it for a dashboard's first paint.
- A `.app` declaring `permissions.actions` names connector tools like any Action. Declarations
  are lowercase, so use a connector wildcard (`mcp__jira__*`) for a server whose tool names
  have capitals.
- Tool input schemas come from the connector and can change; read them with `schema(id)` or
  `list({ includeSchema: true })` rather than guessing.
- Connector tools are for previews and `.app`s opened in Arg. A deployed Site or `.server`
  calls Actions with its own token, which owns no connectors.

### Running an integration action from chat

1. `search_actions({ provider: "slack" })` for that service's actions and their input schemas.
2. Pass the `connection` id. Your system prompt names the connected services and their connection ids; otherwise `describe_action(action_id, "connection")` lists them. **Never invent one.** A service can offer several accounts: the user's own are listed first and each one says whether it is theirs or shared with them. A call on a shared account is recorded by the service under whoever connected it, so when more than one can do the job, use the user's own unless they name another.
3. `run_action({ action_id: "slack_send_message", input: { connection: "<id>", channel: "C01ABC123", text: "..." } })`.

A `not_configured` failure means the account is disconnected or the grant is missing a scope - tell the user to reconnect that service rather than retrying or trying a different account.

Use a service's returned names and ordinary Markdown links when referring to its resources in a reply. Encoded IDs belong in action inputs, and a provider's mention syntax is not a portable link. For Slack, `slack_resolve_references` takes `connection` and `text` containing references such as `<#C01ABC123>` or `<@U01ABC123>` and returns `markdown` plus structured `references` (`kind`, `id`, `label`, `url`). Use that Markdown in Arg replies on every client. It looks up at most 25 distinct references with the app's access, keeps unavailable names as IDs, and leaves code literal; it sends nothing and notifies nobody. Slack-delivered agent replies use the same resolver, native channel links, and non-notifying member profile links.

`slack_send_message` posts as the app; `slack_send_message_as_me` uses the connection owner's user grant. A successful post returns `message.user`, the author ID. Resolve that member with `slack_get_contact` if you need their name, and read the posted message with the history/thread actions if verification is needed. App metadata such as `bot_profile` alone is not evidence that a send-as-me action posted under the wrong identity.

### Calling an endpoint that has no dedicated action

Every connected service also has a generic `<provider>_api_request` action (`github_api_request`, `notion_api_request`, `google_drive_api_request`, …) that calls any endpoint of that provider's API as the connected account - Arg attaches the credential, so never pass one. It runs only on a connection the user owns: a connection someone shared with them is refused, so use a dedicated action there or connect their own account. Use it when `search_actions({ provider })` has nothing that fits; prefer the dedicated action when one exists. `github_api_request` refuses a `POST git/trees` (with `base_tree`) or `PUT contents/:path` that would replace a file of 1 KB or more with under 10% of its size: the local copy is usually never downloaded or the wrong file, so re-download it from the repository and re-apply the edit. Pass `allow_shrink: true` only when the file is meant to become that short.

- `method` + `path`: the path is relative to the API base named in the action's description (e.g. `/repos/{owner}/{repo}/releases` on GitHub, `/databases/{id}/query` on Notion), never an absolute URL. Read the provider's own API docs for the path and payload.
- `query` (object; an array value repeats the key), `headers` (object; `Authorization`, `Cookie` and `Host` are refused, credential headers are always Arg's).
- One body kind: `body` (JSON, sent as `application/json`), `form` (url-encoded - Stripe, Twilio and many Slack methods want this), or `raw_body` + `content_type` for anything else. GraphQL providers (Linear, monday.com, GitHub GraphQL) are a POST with a JSON `{query, variables}` body.
- `host` picks an alternative API host where a provider has several (Google Drive: `sheets`, `docs`, `slides`, `drive_upload`; Twilio: `lookups`, `messaging`, `verify`, …; Microsoft: `graph_beta`); the action's description lists them.
- `output_path` saves the response bytes to a workspace file (exports, PDFs, media) instead of returning them.
- The output is `{ status, headers, body, body_format }` with `body` parsed when the response is JSON. A 4xx/5xx fails the run and the error message carries the provider's response, so read it before retrying - it usually names the bad field or the missing permission.

```
run_action({ action_id: "github_api_request", input: { connection: "<id>", method: "GET", path: "/repos/arg-ai/arg/releases", query: { per_page: 5 } } })
run_action({ action_id: "stripe_api_request", input: { connection: "<id>", method: "POST", path: "/customers", form: { email: "a@b.co", "metadata[plan]": "team" } } })
```

## Running an action from an automation

The same registry backs `.automation` files, so anything runnable here is runnable on a
schedule or a trigger. Two ways to author it:

- **Visual `.automation`** — a node with `kind: "run-action"` and
  `config: { action_id, input }`. Templates flow in and out normally, so
  `{{ previous.output.text }}` works as an `input` value and the next node reads
  `{{ node.output.output_path }}`.
- **`.arg/workflows/*.yml`** — `uses: action/<action_id>`, with `with:` holding the
  action's own input.

Either way the run is audited in ClickHouse `action_runs` with `surface: "automation"`. Durable
write/async runs also land in Postgres for `list_runs`; a sync read returns inline and may be
audit-only. **Every** node with a dedicated kind - the file
nodes, `code`, `http-request`, `run-agent`, `run-automation`, `automation-run-status`,
`automation-run-cancel`, `send-notification`, the media nodes,
`screenshot`, `fetch-web`, `extract-data`, `apify-actor` - bridges onto one of these actions underneath, so
they share this persistence rule too. Keep using those kinds; they just have a friendlier config
shape, and they keep their own output key names (`output.path`, `output.image_url`) alongside
the action's (`output.output_path`, `output.asset_url`).

## Tips

- **Search before you run.** Pick model ids from `describe_action`; guessing fails.
- **A queued/running job isn't a failure** - inspect it with `list_runs`; don't re-run it.
- **After success, the file is at `output.output_path`** — that's what to open, embed, or edit next.
- **One file in, one file out** per action.
- **Don't hand-roll what an action does** — for media, transcription, screenshots, or conversions, an action is more reliable than writing bytes yourself.
