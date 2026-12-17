---
name: smp-playbook
description: >-
  Build a free SaaS Management Platform (SMP) module on Semantius. Use for
  requests to build a free SMP, saas management, shadow it or saas license
  management system, in any wording. Typical entities: SaaS Application,
  Vendor, Contract, License, License Assignment, Renewal.
dependencies:
  - use-semantius
---

# SMP Playbook

Build my SaaS Management Platform (SMP) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on your instance is unknown until the
module-exists check below — if it exists, extend it; if not, build it new:

> "I'm looking for a way to see every SaaS app our company pays for, cut wasted
> licenses, and never miss a renewal. Build my SaaS Management Platform (SMP)
> module with Semantius."

Entity hints — proposals, not schema. Names, states and
cardinalities are refined with the user and deduplicated against your
instance; expect them to differ:
SaaS Application, Vendor, Contract, License, License Assignment, Renewal.

Domain notes — refined against how market leaders model this;
challenge them like the hints:
- Shadow IT is a status, not an entity: an application employees use without
  approval moves discovered -> sanctioned/rejected (Torii application states;
  ServiceNow calls it unmanaged).
- Subscription and License are one thing in most leaders (Flexera:
  subscriptions "can also be called SKUs, subscription plans, licenses,
  license plans, or entitlements"); ServiceNow alone splits owned rights
  (Entitlement) from consumed seats (Subscription, one row per user). Do not
  model Subscription + License + License Assignment as three entities without
  asking.
- Renewal is mostly derived from contract dates and usage; leaders rank
  renewals by savings potential rather than storing a renewal record per se.
- Vendor is weak in the leaders (Zylo: Suppliers; Torii: Application Owner is
  the first-class record); keep it only if vendor-level spend and contracts
  matter to the user.

Requirements, checked first in step 1 — nothing is built before
they are met, and anything missing is offered together, not one
surprise at a time: a Semantius instance, the use-semantius skill,
the Semantius CLI, and Bun. npx skills is optional: it keeps both
skills updated and counted. Tell the user this list up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking environment and updating skills…" — can take ten
   seconds or so. Bun runs the check script, so if Bun itself is
   missing, offer to install it first (https://bun.sh); the script
   cannot report its own missing runtime. Then, from this skill's
   directory, run `bun scripts/check-install.ts`. It updates
   use-semantius and this playbook via `npx skills` when
   available (so this run uses the latest versions), then verifies
   install provenance, Semantius CLI and Bun. Follow its verdicts
   together, not one at a time: "stop" = offer to install the
   missing piece, install on yes, rerun the check; only stop if
   the user declines. "warn" = proceed, but tell the user the
   command. Re-read both skills after running it, since the update
   may have changed either. CLI currency per use-semantius docs;
   outdated means warn, never stop; no network, skip silently.
2. **Module-exists check.** Tell the user "Checking your instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `smp` ("SaaS Management Platform") already exists, and
   ranks other modules by key-entity overlap. Exact hit or strong
   overlap: extend/refine that module — never rebuild. Inspect
   existing entities (users, departments, people) and reuse via
   use-semantius deduplication.
3. **Short-form challenge.** Entities, relationships, states,
   cardinalities, roles/visibility, awkward cases — presented for the
   user's challenge before anything is created. Domain modeling is
   generated here, from the prompt and hints above; nothing is frozen. First ask upfront: "There are 5 decisions where
   implementations diverge. Take the recommended options, or decide
   each yourself? We recommend deciding — the tailored model fits
   better." Recommended = the bracketed defaults below, applied
   without asking further. Deciding = walk the list; each is a real
   divergence, not a modeling fact:
   1. Track shadow IT — applications employees use without approval — or
      sanctioned applications only? [sanctioned only, unless the prompt asks
      for shadow IT]
   2. App catalog with employee access requests and approvals, or IT-managed
      inventory only? [IT-managed only, unless the prompt asks for a
      catalog]
   3. Subscription separate from License (owned rights vs consumed seats),
      or one License entity? [one License entity]
   4. Workflows, alerts and optimization recommendations as records, or
      platform Tasks? [platform Tasks]
   5. Track AI and consumption-based spend beside seat licenses? [no, unless
      the prompt asks]
4. **Build** the approved model per use-semantius, as module
   "SaaS Management Platform" with slug `smp` — exactly
   that name and slug, so the next run's check finds it. Verify:
   module verification ends "Nothing created or changed".
5. **Report the counts first.** The final response opens with the
   verification run's `first line:` unchanged — entities, fields,
   rules and relationships created. These numbers are the headline
   result and must always be shown; never omit, paraphrase or
   partially restate them, and never skip the verification run that
   produces them.
