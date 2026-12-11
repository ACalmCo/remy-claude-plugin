---
name: craft-journey-brief
description: "Turn a rough UX question, URL, Figma prototype, screenshot sequence, or existing Remy journey into a visitor brief. Use to scope a path, choose evidence and safe stopping points, preview settings, and optionally save a new or revised journey. Not for running it now or interpreting results."
---

# Craft a journey brief

Start with the visitor's decision, not a list of things to audit. If the request is “test checkout,” ask what would count as success: seeing the delivered price, or actually placing a test order? Prefer one useful draft with stated assumptions over a long questionnaire. Do not assume permission to place a test order.

## Ground the draft

- If connected, use `whoami` for the selected team and scopes, then `list_domains` and `list_journeys` filtered by `domainId`. Match by home page and purpose, not just title. If ambiguous, let the user choose the domain, existing journey, or a new one. For an edit, read `get_journey` with `includeRuns: false` before drafting.
- Read `list_domain_personas` and `list_domain_lenses` for that domain. Use actual names and assigned group/member pack IDs, not inferred ones. If disconnected, draft from what the user supplies; label unverified settings, don't invent IDs or claim to have visited a page. Reconcile with Remy before offering to save.
- Identify source, visitor, one intended outcome and anything the agent must enter. Ask only for missing facts that would change the route, safety or evidence. Write the brief in the page language unless asked otherwise.

## Write the `description` the agent will receive

**Goal:** In one sentence, give the visitor's context and one concrete destination, action or outcome. Without one, the compiler treats the brief as observe-only.

**Path:** Give a short sequence of milestones, not selectors or a click script. Name every page, state and flow stage that **must** be seen. Spell out counts and conditional follow-ups. Include every literal search term, product, budget, date or fictional form value the agent needs. The compiler does **not** copy or derive inputs from `startUrl`, persona or domain context. For live forms, enter the form and inspect guidance or safe validation with fictional values rather than just reading the landing page.

**Focus on:** Ask questions that the collected evidence can answer. “Can the visitor explain the fee?” is a question; “open the fee breakdown” belongs in Path. If a necessary view is absent from Path, asking about it won't send the agent there.

**Stop when:** Name the observable end state, then explicit prohibitions. On live sites, default to the last reversible step before purchasing, payment, booking, real personal data, login, account creation or submission. Inspection and preparatory filling need no special permission. If the user explicitly authorizes a persistent change, put the precise action, test environment/data and limit **in the description**. Use dedicated test access, never pasted secrets. Negative constraints win; if permission is ambiguous, stop or clarify.

**Change the route for the source:** For a Figma prototype, use the prototype link as the URL source and match the viewport to the frame. Traverse the entire mock, including simulated submission and confirmation. Pick offered options instead of typing; scroll clipped frames, click blank spots to flash hotspots, and check required boxes. Stop at the prototype end, loop or clear dead end; don't follow it into a live commitment. For static images, use **Goal** (what the viewer needs to understand) and **Focus on** only. The review is observe-only: no navigation, typing, transitions or submission to verify.

See [brief patterns](references/brief-patterns.md) for worked briefs, rewrites and the compiler checklist.

## Preview settings beside the full brief

| Setting | What to show or preserve |
| --- | --- |
| Target | Team, domain, new vs existing journey, title (1–255 characters). For URL sources, use a complete HTTP(S) `startUrl` or the domain home page. |
| Screens | `sourceKind: "images"` needs 1–25 **ordered** `imageIds` already uploaded to this domain. Ask the user for these; no upload tool. Omit `startUrl`. Images are on-demand. |
| Viewport | `laptop-1280` (default, 1280×1080), `laptop-1440` (1440×1080), `phone-393` (393×727). One run per selected profile; don't multiply profiles without a reason. |
| Perspective | At most one catalog persona: exact string or single-item array. Never split on commas. It changes how evidence is evaluated, not run count, inputs or permissions. |
| Lenses | Baseline friction always runs; it is not selectable. Optional `lensGroupIds` select whole groups; `lensPackIds` select individual packs and combine with groups. On `update_journey`, sending either field replaces the entire optional lens selection. |
| Cadence | Prefer on-demand unless recurrence is wanted. Always send `disabled: true` on `create_journey` for on-demand journeys; omitting it may use the instance default (weekly recurrence). Scheduled URL journeys use `disabled: false` with `scheduleHours` of 24, 168, 336 or 720. |
| Report | `short` by default; `detailed` for deeper evidence. Do not offer `presentation` for new journeys; it isn't built yet. |

## Save only the approved version

Show the **entire brief**, effective settings and, for edits, what will change or be cleared. Creation queues the first analysis after **five quiet minutes**, even on-demand. Changes to description, start URL, viewports, persona or lenses queue a fresh analysis on the same debounce; a title-only or identical save does not. This is separate from permission to perform actions on the site.

Ask explicitly whether to save this version to the named team/domain. A draft, silence or a request for revisions is not confirmation. After confirmation and with `remy:write`, call `create_journey` with `domainId`, `title`, `description` and agreed options, or `update_journey` with `journeyId` and omit unchanged settings, including viewports and cadence. Send empty `personas` only to clear the persona.

For a lens edit, send both `lensGroupIds` and `lensPackIds` with the complete intended selection (use an empty array for a category with no selections). Sending only `lensGroupIds` drops previously selected individual packs. To preserve lenses unchanged, omit both fields; to clear all optional lenses, send both arrays empty. Skip a no-op update. Return the actual journey ID and expected queue behavior; don't trigger a run or publish a link.
