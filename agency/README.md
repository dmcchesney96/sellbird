# Sellbird integration — candidate / not yet installed or tested

This fork is the standalone outreach repository. Its current owner is dmcchesney96; intended organization owner is McChesney-Web-Design, pending transfer. Keep all real prospects, evidence, credentials and local runtime data outside tracked files.

## Supported configuration
Upstream docs: https://github.com/dmcchesney96/sellbird/blob/main/docs/skills-and-agents.md and https://github.com/dmcchesney96/sellbird/blob/main/docs/configuration.md.

On a macOS or Linux computer with Python 3.11+ and Node, clone the fork, create a venv, install with pip install -e ., and install/check the exact Codex CLI version documented in docs/codex.md (0.159.3 at review). Sign in with ChatGPT, not an API key. Do not replace an existing Codex installation blindly; isolate the pinned version if necessary. Run sellbird status --check before model use. Windows Codex and the upstream Docker Codex path are unsupported in the reviewed version.

The tracked agency/email_rules.md is the canonical writing policy. The fork's default writer.email_rules points to it. If a local config exists, update its writer.email_rules explicitly to agency/email_rules.md; do not keep conflicting legacy rules. Copy sellbird.yaml to sellbird.local.yaml only if no local config exists; otherwise back up and edit the existing local config, preserving other required keys. Set the following keys (merge into existing mappings):
```yaml
brain:
  provider: codex
  model: "" # select a supported model after checking account catalog
writer:
  email_rules: "agency/email_rules.md"
  require_tip: true
  site_facts: false
  sequence_length: 1
channels:
  email:
    provider: gmail
    require_approval: true
    follow_ups: false
    send_to_risky: false
    max_daily_sends: 10
    per_inbox_daily_cap: 10
  linkedin:
    enabled: false
usage:
  max_daily_claude_percent: 20
```
The 10 limit is a future defense in depth, not a sending authorization or a draft quota; 20% is a suggested initial quota ceiling, not a guaranteed cost or available usage. Keep model settings supported by the pinned version. Configure persona/product and ICP locally, not in Git: Daniel McChesney, McChesney Web Design, Monroe/Union County NC and surrounding towns, local home-service contractors (landscaping, grading, concrete, tree service, hardscaping), owner/manager, website options from a simple one-page site to a detailed multi-page build, optional original job photography; do not quote prices in outreach or promise outcomes. Use free discovery only; no paid provider, warmup purchase, extra API spend or API-key fallback.

## Strict draft-only pilot
Do not start the heartbeat (sellbird run), autostart, or any scheduled campaign yet. Default approval mode is NOT a hard no-send mode; human approval may trigger delivery. Set sellbird sending pause and verify the pause, but do not rely solely on it. Initially leave all live mail credentials disconnected. Use a manually reviewed prospect list and the writer in an isolated offline/test harness (or ChatGPT with these rules) to produce at most ten review packets per manually requested batch. Confirm actual writer entrypoint and test behavior before enabling any live loop. No automated sending, approvals, schedules, or follow-up delivery. Never click Approve/Approve all in the Sellbird Outbox during pilot. Draft review happens outside send approval. Do not create a new mailbox or connect Church Gmail. ChatGPT's Gmail connector is separate from Sellbird local OAuth; it cannot be inherited by the Codex writer, which intentionally has no tools. If a Gmail draft is requested, use only an explicitly verified Web Gmail account; if account identity is ambiguous, stop. Any future local Gmail OAuth requires explicit authorization and checking the exact account identity; no other inboxes connected. No secrets in Git.

## Batch and evidence
Discover free candidates or import a manually vetted list. The default website discovery will underperform for companies with no website: use public business profiles and project posts to verify specific work, current business status, and contact source, and record evidence in private local data. Distinguish a published address from independent deliverability verification; do not guess an address or claim a company lacks a website without checking. Exclude existing customers, duplicates, opted-outs and unresolved evidence. Never infer personal attributes. Cap drafts at ten per manually requested batch; fewer if insufficient verified prospects. Show each company's source URL, observed detail, recipient/address status, subject, exact plain-text draft and review status; private notes never go in the email. If no verified detail, skip. No first-email statistic by default. Review all messages individually.

## Experiments and release gates
First test family sentence present versus absent, all other messaging and prospect mix held as consistent as possible; then, only after finishing that test, consider testing first-email statistic versus none. Until sending is separately authorized, test draft quality only; reply rates cannot be measured. Future sending requires a verified business mailbox, deliverability checks, valid business postal address, opt-out/suppression handling, legal review, explicit authorization and tests proving no wrong-account or unauthorized sends. Test with synthetic records, not real recipients: missing evidence, unverified address, duplicate/opt-out, wrong mailbox, prohibited private link, first-email statistic, no-send paths. Record test results before promoting setup. Never enable autopilot. No scheduling in this task.

## Agency workflow handoff
Use [research.md](research.md) for the standalone research process and [research-handoff.md](research-handoff.md) for the research-to-writer contract, native CSV import limitations, private evidence sidecar and required pilot acceptance checks. Keep the upstream engine separate from the website toolkit. No duplicate engine or runtime dependency on the website toolkit.
