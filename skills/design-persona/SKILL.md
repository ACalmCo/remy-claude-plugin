---
name: design-persona
description: "Design a reusable Remy domain persona from a visitor decision, constraint, or research insight. Use to review a persona catalog, draft a distinctive evaluation perspective, or save an approved persona. Not for assigning personas to journeys or supplying form data."
---

# Design a domain persona

1. **Find the context.** Use `whoami` and `list_domains` to resolve team and domain; ask when ambiguous. Read `list_domain_personas` for the complete catalog. Suggest an existing fit before proposing a near-duplicate. Offline, offer a draft marked “not checked against the catalog.”
2. **Find the decision.** Ask what the visitor is choosing, what they already know, and what evidence would make them proceed or hesitate. Include time, language or accessibility constraints only when they materially change the decision. Prefer a research-backed detail or an explicitly marked hypothesis to a demographic cliché. Don't include real people's identifying details.
3. **Write a name and a short description.** For example: **Buyer comparing delivered costs** — “Compares the amount due today across suppliers. Distrusts a low item price if delivery fees appear only after entering checkout; looks for a total and a returns condition before choosing.” This gives the analyzer a perspective, not a click path. A persona is neither test input nor authorization. A journey takes at most one persona; adding it does not create another run.
4. **Preview, then ask.** Show team/domain, exact name (1–255 Unicode code points) and description (1–2,000 Unicode code points). Names are case-sensitive; preserve punctuation and commas, including in `Günther, 25, Father of 2 Kids`. Never split a name into a list. Ask whether to save exactly this reusable persona. If an identical entry exists, offer to reuse it without writing.
5. **Save only after explicit confirmation.** With the domain verified and `remy:write`, call `create_domain_persona` with `domainId`, `name` and `description`. On `409 conflict`, re-read the catalog: that exact name has a different description. Present the existing version; offer reuse or a distinct, meaningful name. Never overwrite, silently rename or retry a changed draft without confirmation. Saving does not attach it to any journey.
