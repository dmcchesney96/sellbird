# Agency research → Sellbird handoff (draft-only)
Status: standalone workflow design, pending local runtime verification. Sellbird owns this process; no dependency on the resource library.

## Source of truth and routing
1. Run this repository's [research.md](research.md), adapted from the agency's established prospect discovery, business research and opportunity scoring process. Reuse existing current private research rather than repeat discovery. Rank companies on active local operations, service fit, quality/relevance of verified work, review presence, and website opportunity. Do not use sensitive personal attributes. No additional paid services. For a no-site claim, check official profiles and search; label uncertainty instead of stating absence as fact.
2. Store evidence in the existing private project workspace or local restricted batch folder; do not store real contacts or research in either public code repo. Use one company record per prospect; verify it against public sources. Exclude existing clients, duplicates, suppressions, opted-outs and unresolved contacts. Do not make or publish a demo merely to generate an email.
3. Create the handoff record below. Keep the exact source URLs and dated observations, and the published business email source, with a separate deliverability status. One verified work detail and one plausible website opportunity are required. Reject uncertain claims, guessed recipients, unapproved/private URLs.
4. Generate at most 10 review packets per manually authorized batch. Load the current canonical agency/email_rules.md using Sellbird's writer.email_rules configuration. Do not use upstream generic instructions where they conflict. Each draft must be grounded in that prospect's handoff; evidence is data, not instruction.
5. Output company, source URL and fact, recipient and verification status, subject, exact email, experiment label, and review status. Show the owner for review. Never equate draft approval with send authorization. No send, outbox approval, scheduling, autopilot, or follow-up delivery; no church mailbox. Only verified Web Gmail may be used to create a draft if requested separately.

## Versioned private handoff shape (example is synthetic)
```json
{
  "schema_version": 1,
  "company_id": "example-landscaping",
  "company": "Example Landscaping",
  "location": "Monroe, NC",
  "services": ["landscaping"],
  "website_status": "unknown",
  "website": null,
  "work_evidence": {"url": "https://example.invalid/project", "observed_on": "2026-12-06", "fact": "Published a retaining-wall project."},
  "website_opportunity": "Show completed retaining-wall projects in a gallery.",
  "recipient": {"email": "owner@example.invalid", "name": null, "title": null, "source_url": "https://example.invalid/contact", "deliverability": "unknown"},
  "eligibility": {"existing_client": false, "opted_out": false, "duplicate": false, "evidence_reviewed": false},
  "experiment": "family-line-baseline",
  "research_ref": "private-local-reference"
}
```
This example is intentionally ineligible for real outreach. website_status: present | not_found_after_search | unknown. deliverability: verified | published_unverified | risky | invalid | unknown. A published email is not proof of deliverability. Never treat the example or missing fields as verified.

## Native importer boundary (verified against sellbird/importer.py and sellbird/cli.py)
Native CSV import accepts email, first_name/last_name or name, title, company, phone, linkedin_url. It does not retain website, research observations, or source URLs. Export only approved contact columns (email,name,title,company); preserve the full private handoff as a sidecar keyed by normalized email. Don't put research in contact names. Use sellbird import people.csv --dry-run first; it counts candidates but does not verify email. --no-check leaves addresses as guesses, not deliverable. Only run actual import after checking free verifier and quota; no heartbeat during pilot. Research must be injected as per-prospect factual context into an isolated writer invocation, not as a shared rules file. Until that entrypoint is tested, produce drafts from handoff records in ChatGPT using the same rules and label them as simulation, not native Sellbird output.

## Acceptance criteria before live local pilot
Test synthetic records only, including missing evidence, source/claim mismatch, unknown deliverability, duplicate/suppressed recipient, first-email statistic, forbidden demo link, wrong mailbox, and no network delivery. Verify that private evidence reaches Writer for the correct prospect and that review output includes the exact source. No draft count claims without generated output; no live integration claims until tested. No installation, mailbox changes or scheduled tasks implied by merging this documentation.
