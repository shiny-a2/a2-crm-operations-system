# Changelog

## 2026-12-29 — Persian note review preview

The prototype now checks permission specifically for note drafts. Access to unrelated voice features cannot authorize a note. Local inbox and operator page tests verified manual saves with the preview enabled and disabled.

A synthetic browser preview lets staff edit or discard a proposed note while preserving typed text. Only the existing save button submits it. Local Chrome and WebKit checks covered cancellation, access loss, errors and manual confirmation. Speech accuracy and production deployment remain unverified.

## 2026-12-20 — Historical follow-up reports

The offline preview records assignments, contacts and promises. Repeated deliveries count once. Late replies and corrected deadlines can update subsequent reports while earlier reports remain reproducible.

Synthetic tests covered retries after restart, local midnight and corrections. Live dashboards and sales attribution are still outside this preview.

## 2026-12-16 — Independent sales opportunities

A local preview keeps opportunities separate even when they share a contact method or a reviewed customer. A conflicting edit returns the latest revision and changed fields. Explicit customer links and corrections retain their history.

Nine synthetic checks cover independent records, competing edits, saved history and rollback. The preview has no live customer data or production integration.

## 2026-12-16 — Reliable save feedback preview

The CRM development candidate distinguishes a confirmed save from a failed or conflicting edit. Partial edits preserve unrelated fields. Repeating a request with the same operation key avoids duplicate records, and unchanged stages produce no extra notification.

Local tests used a disposable database, independent clients and simulated notifications. They covered interrupted saves, competing edits and repeated submissions. Live forms and provider delivery remain outside this preview.

## 2026-12-16 — Response and consultation rate preview

Offline reporting checks now count each eligible request once, including chat requests without a phone number. Consultation conversion counts a completed consultation once even when multiple orders follow. These checks help managers distinguish a measured zero from an unavailable rate.

Eleven synthetic tests cover channel totals, repeated activity, observation windows and interrupted reads. Incomplete snapshots withhold new figures. Live data connections and dashboard presentation remain pending.

## 2026-12-16 — First-response timing preview

An offline CRM check now distinguishes attempted outreach, a human response and later follow-ups. A later call preserves the original response time. Automated acknowledgements and unanswered attempts leave the response clock open.

Ten synthetic tests cover deadline boundaries, delayed records, time-zone conversion, repeated records and independent requests. Live channel mapping and report integration remain pending.

## 2026-12-16 — Opportunity conversion preview

Ten synthetic checks cover cohort timing, repeat purchases, competitor outcomes, reversed orders, incomplete observation periods and inconsistent data. Reports can distinguish a measured zero from a rate that is still unavailable. The reference calculation runs offline. Integration with customer-facing reports remains pending.

## 2026-11-24 — Sales lead assignment

New sales leads rotate among available operators. Returning contacts keep their assigned operator, and each new assignment produces one notification for its owner. Support conversations can follow a different department roster.

Eight concurrent workers processed the same forty synthetic leads in different orders. Two eligible operators received twenty leads each, and the database recorded one notification event per lead. The check also covered suspended operators and closed records.

## 2026-11-11 — Delayed storefront promotion

- Moved automatic opening of the existing club promotion from the landing page to the next page reached through an ordinary internal link, while retaining its manual offer control and close behavior.
- Excluded cart, checkout and account destinations from automatic opening and kept shopping pages free of an extra offer tip.
- Checked the deployed public category-to-product journey at mobile and desktop widths in light and dark themes. Source syntax and route regressions passed; the form was not submitted and authenticated flows were not exercised.

## 2026-11-06 — Storefront invitation layout stability

- Stabilized a customer-facing invitation before reveal so its first layout does not produce a large mobile page shift or force an unsolicited focus change.
- Kept keyboard entry, dismissal and reopening usable, with a larger close target and readable placeholder text in both themes.
- Compared five throttled mobile runs against the prior asset, then checked the deployed asset and interaction in mobile and desktop light/dark views. Three live mobile product runs stayed below 0.001 CLS. Field Core Web Vitals remain subject to Google's collection window.

## 0.3.54 - Independent Education Node demo

- Published an independently packaged Node CRM/student-advisor demo with isolated synthetic workspaces and four capability-bound roles.
- Connected student consent and review requests to the existing counselor queue and session lifecycle; replies remain explicitly simulated.
- Archived the former WordPress version recoverably and verified the public demo, responsive light/dark views, tenant denial cases and disposable archive restoration. No real student records were migrated into the demo.

## 0.3.53 - Education workspace refresh

- Aligned Education operator and admin workspaces with the current A2 visual family, including consistent navigation icons, clearer forms and the shared sun/moon/automatic control.
- Moved the existing Education installation to its dedicated address while preserving CRM accounts, roles and business records.
- Verified authenticated responsive presentation, published asset consistency and database transfer integrity. The separate student-guidance candidate remains synthetic and undeployed.

## 2026-10-27 — Effective-dated commission reporting

- Apply a changed product-group commission rate from its agreed effective date in the store timezone while preserving earlier sales rules. Later refunds reverse the original sale rate.
- Show separate rate periods in financial and management reports, and rebuild derived summaries without rewriting sales or cash records.
- Passed synthetic boundary, gateway, split-payment, refund and cache checks, then reconciled read-only production results before and after deployment. An optional independent calendar cross-check ran locally because the server lacks that extension. Business rates, dates, customer records and financial amounts remain private.

## 0.3.52 - Catalog invitation preview

- Documented a private catalog invitation candidate, its keyboard and motion behavior, browser preview coverage, and remaining release checks. See [catalog invitation preview](docs/engineering-notes/catalog-invitation-preview.md).

## 0.3.51 - Education role workspace and search

- Added distinct operator, sales manager, and executive review experiences to the private Education CRM, with financial values separated by currency and internally recorded receipts labeled accurately.
- Added permission-scoped search across customer, organization, sales, and activity records, plus clearer profile activity filters and a saved light/dark preference.
- Verified synthetic role isolation, direct search navigation, responsive browser behavior, WordPress integrity, and staging backup recovery. Client acceptance and production approval remain pending.

## 0.3.50 - Education review verification

- Added separate expected and observed behavior to the private Education CRM's issue reports.
- Required a reviewer's verification before a manager can close a fixed issue, with scoped visibility and change history retained.
- Checked the synthetic sales and spreadsheet workflow, four review roles, responsive views and backup recovery. Client acceptance remains pending.

## 0.3.49 - Education interface clarity

- Grouped the private Education CRM review views around daily work, customers, sales and management, with clearer Persian guidance in each view.
- Placed overdue and open follow-up actions ahead of supporting overview metrics, using existing role-scoped counts.
- Checked admin and operator navigation in light/dark desktop/mobile layouts; client usability acceptance remains pending.

## 0.3.48 - Education client review readiness

- Improved human review of customer relationships and made manually entered demo records reachable in the CRM workspace.
- Added a private, role-scoped feedback workflow and clarified lead conversion separately from opportunity win rate in management reports.
- Verified synthetic role, financial, browser, migration and encrypted recovery checks, with staging health and backup freshness monitored locally.
- Client acceptance and production approval remain pending; no customer data, screenshots, credentials or private source are published here.

## 0.3.47 - Education review experience

- Added a Persian, responsive login design for the private Education CRM's client review environment.
- Unified the login and operator workspace typography using an existing self-hosted Persian typeface.
- Verified light/dark desktop/mobile layouts, login controls, and existing role-scoped CRM workflows without publishing private assets or credentials.

## 0.3.46 - Education public staging review

- Documented configurable B2B organization stages, scoped filters and exports, and validated educational profile fields in the private Education CRM.
- Confirmed the isolated WordPress CRM is available for client review over HTTPS after responsive browser, role, synthetic workflow, and recovery checks.
- Kept customer data, credentials, private source, hosting details, and AI integration outside the public showcase.

## 0.3.45 - Education internal notifications and audit view

- Documented a role-scoped overdue-work inbox and bounded manager audit timelines in the separate Education staging CRM.
- Verified repeat migration, synthetic API and role checks, backup restore, and responsive light/dark browser controls.
- Kept external delivery and AI integration disconnected; public DNS and HTTPS acceptance remain pending.

## 0.3.44 - Education B2B operations and bot-source review

- Added organization contacts, a service catalog, and non-financial contract status records to the separate Education staging CRM.
- Verified scoped API access, migration repeatability, a disposable backup restore, and responsive B2B forms using synthetic records.
- Completed a read-only review of the existing bot's reusable patterns and documented the tenant and budget boundaries for a future shared AI service. Public HTTPS and AI integration remain pending.

## 0.3.43 - Education pipeline policy and AI boundary design

- Added configurable student stage labels and allowed transitions to the separate Education staging CRM, with manager-only policy edits and protection for stages already in use.
- Verified stage policy, role boundaries, and the editor with synthetic API and responsive browser checks.
- Documented a future shared, tenant-isolated AI service with approved knowledge and budget controls. No AI integration or public HTTPS acceptance is claimed.

## 0.3.42 - Education CRM workflow expansion

- Added scoped B2B interaction history, student stage history, internal first follow-up tasks, and recent-activity reporting to the separate Education staging CRM.
- Verified the isolated WordPress core against its official package and repeated synthetic role, API, browser, and backup checks.
- Prepared a single-subdomain DNS route while keeping existing domain delegation and services intact. Public HTTPS acceptance remains pending.

## 0.3.41 - Education CRM revision safety

- Made record updates reject stale versions at the database write boundary, protecting student and B2B organization edits from concurrent overwrites.
- Rechecked the isolated staging workflow with synthetic records; public DNS and HTTPS acceptance remain pending.

## 0.3.40 - Education staging target correction

- Corrected the earlier staging status after verifying the intended server through read-only access and checking baseline capacity and existing service health.
- Kept public deployment and application acceptance pending, without disclosing private hosting details.

## 0.3.39 - Education staging status

- Updated the education prototype's public status: its local workflows remain available for review, while staging awaits hosting access and environment checks.
- Avoided implying a deployment or migration had occurred; hosting details and credentials remain private.

## 0.3.38 - Education CRM adaptation note

- Documented a separate education-focused WordPress CRM prototype that reuses operator workflow patterns with isolated data and consultant-scoped access.
- Clarified that the operator workspace, follow-up queue, and reviewed student-profile flow are local demo features; public staging, external AI delivery, and Node.js migration are still pending.
- Kept private source, customer data, credentials, hosting details, and internal integration contracts out of the public showcase.

## 0.3.37 - Legacy payment evidence compatibility

- Preserved older correction-payment records in the bounded reconciliation query without broadening recipient attribution. Added a regression for the legacy evidence path.

## 0.3.36 - Date-consistent commission and owner cash reconciliation

- Replaced flattened payment summaries with evidence for individual recipients and payment methods, separating received money from outstanding corrections.
- Unified management and commission calculations, with opening balances, selected-period activity and closing balances.
- Applied product-specific rules with effective dates and recorded refund reversals in their correct periods.
- Prevented repeated fixed compensation when reports are split inside a calendar month.
- Added audited, retry-safe expense entry and an explicit account selector for manual order refunds.
- Checked synthetic regressions and read-only live aggregate reconciliation. Earlier notes describe historical policies; the current implementation uses the reviewed product and payment rules.
- Production source, exact rates, identities, monetary figures and operational records remain private.

## 0.3.35 - Commission Attribution For Offline And In-Store Receipts Note

- Added a public-safe note about making a sales-commission report treat off-gateway receipts consistently: money collected outside the main online gateway (via manual/card-reader channels recorded on the order) earns its own flat rate independent of the main gateway, read from the order's authoritative offline-receipt rows rather than a flattened summary field that could miss it.
- Documented an operator-policy toggle that excludes a direct in-store payment channel (the shop's own card-reader) from commission entirely: its amount is still shown in the breakdown for reconciliation, but it earns nothing, since a walk-in card-reader sale is not a referred/attributed sale.
- Noted that the spreadsheet export and the messaging finance endpoint both read the same shared calculation, so the on-screen report, the export, and the bot can never drift; each rule was staged behind a default-off filter and verified with a before/after run before activation.
- Kept production source, client identity, gateway and channel names, exact figures, order data, and operational paths private.

## 0.3.34 - Production Source Provenance Before Security Refactoring

- Added a public-safe note about capturing the deployed CRM source as a byte-verifiable private baseline before identity, chat, and public-form security work begins.
- Documented the safety boundary: environment-specific configuration stays outside Git, source and JavaScript syntax are checked, and the baseline records provenance without changing live runtime state.
- Kept production source, checksums, filenames, versions, provider configuration, client identity, security findings, and operational paths private.

## 0.3.33 - Signed Loopback For Background Work Without WP-Cron Note

- Added a public-safe note about running a slow background job (e.g. an assistant reply) on platforms where the built-in scheduler is disabled: instead of relying on the scheduler, fire a non-blocking loopback request to a dedicated internal endpoint that does the work immediately in its own request, so the visitor's request still returns instantly.
- Documented protecting that endpoint without a user session: gate it with an HMAC signature (keyed by a platform secret) rather than a CSRF token, and have the background run set abort-tolerance and a higher time limit so it completes after the triggering caller disconnects; keep the scheduler path as a fallback and guard against duplicate work.

## 0.3.32 - Full-Automation Toggle For Assistant Replies Note

- Added a public-safe note about an optional "answer every conversation" mode for the chat assistant: a default-off toggle that, when enabled, has the assistant respond to all conversations and ignore the auto-pause that normally keeps it silent once a human has stepped in or a handoff was requested (the human is still notified on handoff). This makes full automation an explicit operator choice rather than a hidden default.

## 0.3.31 - Async Assistant Reply Off The Request Path Note

- Added a public-safe note about moving a slow assistant reply out of the visitor's request: persist the inbound message and return immediately, then generate the reply in a background job so it runs free of the request-time fail-fast timeout policy and the visitor isn't kept waiting; the UI shows the reply on its next poll.
- Documented two supporting practices: a unique key per inbound message so a duplicate-job guard doesn't collapse rapid back-and-forth, and debug breadcrumbs at every decision point of the auto-reply so a silent skip (such as a conversation a human has already taken over) is easy to pinpoint.

## 0.3.30 - Capturing Customer Name From Bots/Chat Note

- Added a public-safe note about writing a customer's name back into the CRM from conversational channels: a token-protected endpoint that upserts a contact by its messaging-platform id (reusing the existing per-channel id column rather than adding a new one), and an in-chat path where an assistant reply that includes an extracted name updates the conversation's linked contact with no extra network call.
- Emphasized two correctness rules: do a targeted name-only update so unrelated contact fields (phone/email/etc.) are never wiped, and apply a storage-safe name cleanup (normalize alternate letter forms, collapse spacing) distinct from the aggressive search-normalizer used for matching.

## 0.3.29 - Audience Export Should Union All Phone Sources Note

- Added a public-safe note about audience exports that read only the fully-formed "contacts" table and therefore under-count: many numbers live as lighter "lead" records (captured from popups/forms) that were never promoted to a contact. Unioning both sources and de-duplicating by phone yields the full reachable audience.
- Documented preserving consent semantics across the union: consent/opt-out status is taken from the richer contact record, lead-only numbers default to opt-in, and suppression-list membership still forces opt-out — with totals computed over the de-duplicated set.

## 0.3.28 - Per-Integration Timeout Override Under A Fail-Fast Egress Policy Note

- Added a public-safe note about a subtle interaction between a hardened egress policy and a slow-but-legitimate upstream: when the platform clamps every outbound request timeout to a low value for admin responsiveness, a call to an assistant/service that needs several seconds will time out and the dependent automation silently does nothing — even though a manual shell request to the same upstream succeeds (it isn't subject to the platform-level filter).
- Documented the resolution: re-assert a longer timeout for only the specific integration's host via a late-priority request-args adjustment, so the global fail-fast protection stays in force for every other outbound call, and log upstream errors/empty responses behind a debug flag for fast diagnosis.

## 0.3.27 - Cache-Resilient CSRF Token For Public Widgets Note

- Added a public-safe note about a common failure mode for public AJAX widgets on full-page-cached sites: the CSRF token embedded in cached page HTML expires, so requests are rejected and the widget shows a generic error. The fix is to fetch a fresh token at runtime from an always-uncached endpoint on load and to retry once with a refreshed token when a request is rejected as a token failure.
- Noted that this also restores any downstream automatic behaviour gated on the request succeeding (e.g. an automated reply that only runs once the inbound message is accepted).

## 0.3.26 - Consent-Aware Contacts Export Endpoint Note

- Added a public-safe note about exposing a read-only, paginated contacts export for an outreach/messaging integration, authenticated with a dedicated, separately-revocable token (distinct from the main integration token) and disabled by default until that token is set.
- Documented honouring opt-out from every source of truth: the export treats a contact as opted-out if either the contact's consent field says so or the suppression/blacklist list contains the number, and supports an opt-in-only filter so the messaging side never contacts a suppressed number.
- Reiterated pagination and bounded page-size discipline for large directory exports, and constant-time token comparison for the access check.

## 0.3.25 - Optional AI Chat Auto-Reply With Human Handoff Note

- Added a public-safe note about an optional, default-off auto-reply for the website chat: when enabled, an external assistant service answers a visitor's message automatically and the answer is stored as a normal chat message, kept separate from the operator-facing "suggest a reply" capability so each can be toggled independently.
- Documented the human-handoff discipline: the conversation is flagged so the assistant stops and a human is notified both when the assistant itself signals a handoff and the moment any operator replies, so the bot never talks over a human. The after-hours canned message is suppressed while auto-reply is active to avoid conflicting automatic responses.
- Noted a self-healing schema pattern for adding a per-conversation metadata field on older installs (used to carry the paused flag) so the feature works immediately without a manual migration step.

## 0.3.24 - Calendar-Aware Date Sort-Key Note

- Added a public-safe note about normalizing dates before sorting a settlement ledger: manually-entered rows can carry a localized calendar/format (alternate digits, alternate separators, non-zero-padded, or a different calendar system) that a naive string sort misorders. Deriving a normalized canonical date key (converting digits, separators, padding, and calendar) before comparison makes every row sort at its true date regardless of how it was entered.

## 0.3.23 - Chronological Ledger Ordering Note

- Added a public-safe note about ordering settlement ledger lines (receipts and expenses) chronologically rather than by how they were assembled (manual entries before auto-generated ones), so the on-screen tables and the spreadsheet export both read in date order.

## 0.3.22 - Bounded Drill-Down Rendering Note

- Added a public-safe note about bounding how many rows a report drill-down renders at once: render the newest N (with the true total shown and a notice), rather than rendering every record in a bucket and performing per-row external lookups for each on a single load. This keeps "show the list behind this number" fast on large buckets without changing any matching, counting, or calculation logic, and lets the caller request a larger page when needed.

## 0.3.21 - Safe Indexing, Query Robustness, And Self-Service Completeness Note

- Added a public-safe note about adding a dedicated time index to the high-volume events table so time-ranged report drill-downs use an index instead of scanning, applied idempotently on activation/repair.
- Documented replacing an unbounded "build a giant id list in code then query it" pattern with an EXISTS subquery, so a "returning customers" style drill-down can't silently return nothing when the id list outgrows the database packet limit.
- Reiterated the per-request memoization discipline: existence/availability checks that were repeated inside a row loop should run once per request, not once per row.
- Added a public-safe note about completing a self-service surface: an address book that previously showed only a couple of fields read-only is now a full, validated, save-capable form for billing and shipping details.
- Documented resolving foreign-key identifiers to human-readable names (contact and owner) in back-office list views, with an explicit "showing first N rows" notice wherever a list is capped.

## 0.3.20 - Report Buckets On High-Performance Order Storage Note

- Added a public-safe note about extending storage-agnostic order reads from individual customer views to the aggregate management/range reports, so order-based report buckets (successful purchase, cancelled, failed), the funnel "purchased" stage, and failed/cancelled revenue sums stay correct when a store moves orders to a high-performance storage backend.
- Documented centralizing the "customers with orders in status X during range Y" lookup so a single storage-aware implementation feeds every report bucket and drill-down that depends on it, rather than duplicating storage assumptions across many call sites.
- Reiterated the gating discipline: each storage-backend branch is enabled only when that backend is actually active, with the original query retained as a fallback, so stores on the classic backend are byte-for-byte unchanged.

## 0.3.19 - Order Storage Compatibility, Drill-Down Performance, And Invoice Detail Note

- Added a public-safe note about keeping customer order history visible regardless of the commerce platform's order-storage backend: when a store moves orders to a high-performance storage engine, list views that read the legacy storage directly must fall back to a storage-agnostic lookup, and that fallback should be gated so stores on the legacy backend keep their fast path.
- Documented drill-down performance patterns for management reporting: caching per-customer order-status breakdowns, memoizing a repeated lookup so it runs once per customer per request instead of several times, and avoiding an extra lookup for customers with no orders — all aimed at keeping the "show the list behind this number" action responsive.
- Clarified an inclusive-date-range rule (the end day of a range must be fully included) and a status-labeling rule (show the platform's real status name, including custom statuses, rather than a raw internal slug) for order-history views.
- Added a public-safe note about a reporting-consistency fix: a daily trend chart must dedupe by customer the same way its headline metric does, so the chart total and the metric agree.
- Documented enriching a commission/settlement export's order rows with the product name(s) of each order so the invoice detail is self-explanatory.

## 0.3.18 - Operator Console Performance And Cross-Channel Reporting Note

- Added a public-safe note about keeping the operator console responsive by loading expensive per-row enrichments (product suggestions) lazily and cached, scoping lookup maps to the rows actually shown instead of scanning whole tables, and never performing a blocking external AI request during a list render.
- Documented counting in-progress orders via a paginated total rather than loading every record id, as a general pattern for portal summary widgets.
- Clarified a loyalty-points unit rule: in-store amounts captured in the display unit must be normalized to the same base unit as online amounts before points are computed, to avoid an order-of-magnitude under-award on stores configured in the smaller currency unit.
- Added public-safe notes about cross-channel reporting: combined online and in-store revenue summaries on one dashboard (with consistent unit normalization), and per-operator in-store sales (orders, gross, returns, net) attributed to the operator who booked them.
- Documented usability and honesty improvements: searchable in-store customer lists that span all dates, a visible loyalty points-history ledger, removing a perpetually-empty "pending" figure, and hiding navigation entries that have no implementation rather than showing blank panels.

## 0.3.17 - In-Person Orders Visibility And Integrity Note

- Added a public-safe note about always giving operators a direct, range-filtered list of the in-person orders that the summary counters already total, so a recorded sale is never counted-but-invisible, including walk-ins that are explicitly flagged as not yet linked to a customer record.
- Documented promoting a first-time walk-in into a managed customer record at the moment a sale is recorded, so the buyer appears in lists and reporting instead of existing only as a detached order.
- Clarified classification-integrity rules so an in-person customer is not silently reclassified by a later website interaction, and so records with a blank classification are still surfaced rather than disappearing from operational lists.
- Added a public-safe note about counting "today" against the store's local day and recording an audit entry whenever an in-person order is created or edited.
- Documented data-protection hardening as operational boundaries: keeping exported back-office data files out of public reach, neutralizing spreadsheet-formula injection in exports, requiring an action token on a data export, rate-limiting and minimizing the data returned by public lookup/submit endpoints, and constraining a call-recording download to a validated path.

## 0.3.16 - Editable In-Person Select Lists Note

- Added a public-safe note about allowing operators to extend structured in-person order select lists from inside the workflow instead of falling back to free-text fields.
- Documented clearer manual line-item insertion for cases where an in-person product is not represented by the online catalog.

## 0.3.15 - In-Person Store Operations Note

- Added a public-safe note about treating in-person store orders as managed CRM operations with editable customer records, structured payment/source/warehouse metadata, and financial history boundaries.
- Documented return and exchange adjustments as explicit operational events so totals and loyalty feedback can change without hiding what was exchanged or refunded.

## 0.3.14 - Clean Admin Export Route Note

- Added a public-safe note about serving finance spreadsheet exports without admin page chrome.
- Documented using a headerless export path so downloaded files contain only report data.

## 0.3.13 - Clean Finance Export Note

- Added a public-safe note about replacing cluttered report dumps with separated spreadsheet tabs for finance review.
- Documented exporting financial amounts as real spreadsheet number cells instead of formatted text.

## 0.3.12 - Commission Reconciliation Note

- Added a public-safe note about reconciling split-payment or adjusted orders so totals are counted once while payment shares remain visible.
- Documented why finance exports should expose final totals, main payment shares, and remaining collection shares separately.

## 0.3.11 - Commission Remaining Export Note

- Added a public-safe note about separating remaining/extra collection amounts from main product commission buckets.
- Documented a managerial spreadsheet export pattern for commission reports without exposing production order data.

## 0.3.10 - Checkout Acquaintance Reporting Note

- Added a public-safe note about showing checkout questionnaire distributions separately for successful orders and all orders.
- Documented using distinct chart treatments when two adjacent report cards share the same source field but different order scopes.

## 0.3.9 - Source Bucket Separation Note

- Clarified that operator-selected "purchased elsewhere" CRM statuses are a separate reporting bucket from order-attribution source reporting.
- Added a public-safe note about reconciling order-source reports with all successful orders, including Direct, Admin/Internal, Unknown, and checkout questionnaire buckets.

## 0.3.8 - Attribution And Dwell Reporting Note

- Added a public-safe note about deriving external-buyer buckets from order attribution metadata instead of manual CRM statuses.
- Documented event-grouped dwell and no-activity metrics, including warnings when tracking gaps make historical event-based reports incomplete.

## 0.3.7 - Report Lookup Performance Note

- Added a public-safe note about replacing per-record identity lookups in reporting code with a single bulk lookup map.
- Documented preserving lookup precedence while removing N+1 database queries from admin report render paths.

## 0.3.6 - Admin Report Filter Diagnostics Note

- Added a public-safe note about using plugin-specific admin report range parameters when generic date query names can be intercepted by security layers.
- Documented event-table diagnostics as a maintenance pattern for distinguishing empty reports from blocked requests or stale cached HTML.

## 0.3.5 - Direct Admin Route Guard Note

- Added a public-safe note about registering direct admin report routes defensively when an operations page is linked outside the normal menu flow.
- Documented guarded report rendering so runtime failures can surface as admin notices instead of missing-page symptoms.

## 0.3.4 - Report Range Resilience Note

- Added a public-safe note about bounding expensive reporting scans so wide date ranges do not destabilize an admin page.
- Documented cache-key refreshes as part of report performance fixes.

## 0.3.3 - Commission Rule Note

- Added a public-safe note that commission logic should separate category-based product rates from gateway-based payment adjustments.
- Documented mixed-order commission handling as an operational accuracy concern for reporting.

## 0.3.2 - Admin Origin Reliability Note

- Added a public-safe maintenance note for keeping CRM admin actions on the current WordPress admin origin in mixed host/proxy environments.
- Documented report/filter form actions as an operational reliability concern for date-range reporting.

## 0.3.1 - Mobile Floating UI Note

- Added a public-safe engineering note about keeping mobile support and promotion controls above changing bottom navigation and product action surfaces.
- Updated the README quality/failure-prevention path to include measured mobile placement as a maintenance concern.

## 0.3.0 - Activity Layer

- Added roadmap, known limitations, contribution notes, and issue template.
- Added repository, provider adapter, and audit logger samples.

## 0.2.0 - Engineering Case Study Rebuild

- Reworked README around production context, role boundaries, reporting cost, provider failure, and auditability.
- Added architecture map and operational tradeoffs.

## 0.1.0 - Initial Public Showcase

- Published public-safe CRM architecture overview and basic samples.

## Compatibility Notes

- Samples assume WordPress user/capability APIs.
- Provider adapters are illustrative and intentionally do not include real SMS/VoIP credentials or endpoints.
