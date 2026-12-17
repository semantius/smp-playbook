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

Entities — the module's entity list and the scope when every
recommended answer is taken, adjusted only by naming rules and by
deduplication against your instance:
SaaS Application, Vendor, Contract, License, License Assignment, Renewal.

Products followed: Zylo, Flexera One, ServiceNow, Torii, BetterCloud.

Notes — modeling facts the build applies:
- Shadow IT is a status of SaaS Application (discovered, sanctioned,
  rejected), not an entity.
- Subscription and License are one entity in most leaders; a separate
  Subscription entity exists only when the subscription decision below says
  so.
- Renewal dates are computed from Contract dates; a Renewal entity holds the
  renewal work, ranked by savings potential.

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
   lists other modules holding these entities as overlap evidence.
   Exact hit: extend that module — never rebuild. Overlap: judge it
   yourself; generic entities prove nothing, domain entities suggest
   this domain under another name — extend that module instead of
   building a twin. Inspect
   existing entities (users, departments, people) and reuse via
   use-semantius deduplication.
3. **Decisions.** The entities above decide the scope; fields,
   lifecycle states, who takes each step, lists and the instance
   comparison are left to use-semantius. Ask only the decisions — do not present entities,
   relationships, states, cardinalities or roles; use-semantius
   shows the entity list once, before anything is created. First
   ask upfront: "There are 6 decisions where
   implementations diverge. Take the recommended options, or decide
   each yourself? We recommend deciding — the tailored model fits
   better." A reply that takes the recommended options, or no reply
   at all, applies every recommended answer. Deciding = walk the
   list:
   1. Track shadow IT — applications employees use without approval — or
      sanctioned applications only?
      Recommended: Sanctioned only, unless the prompt asks for shadow IT
      - Sanctioned only → no entity added; SaaS Application carries no
        discovery status
      - Track shadow IT → no entity added; SaaS Application gains a
        discovery status (discovered, sanctioned, rejected)
   2. App catalog with employee access requests and approvals, or IT-managed
      inventory only?
      Recommended: IT-managed only, unless the prompt asks for a catalog
      - IT-managed only → no entity added
      - App catalog → adds App Catalog Listing and Access Request
   3. Subscription separate from License (owned rights vs consumed seats),
      or one License entity?
      Recommended: One License entity
      - One License entity → no entity added
      - Separate → adds Subscription, one row per consumed seat
   4. Workflows, alerts and optimization recommendations as entities, or
      platform Tasks?
      Recommended: Platform Tasks
      - Platform Tasks → no entity added
      - Own entities → adds Automation Workflow, SaaS Alert and Optimization
        Recommendation
   5. Track AI and consumption-based spend beside seat licenses?
      Recommended: No, unless the prompt asks
      - No → no entity added
      - Yes → no entity added; usage and cost fields on SaaS Application
   6. Vendor as its own entity, or a name on the application?
      Recommended: Vendor entity
      - Vendor entity → Vendor stays in the entity list
      - Name on the application → removes Vendor; vendor name and owner
        fields on SaaS Application
4. **Build** per use-semantius, as module
   "SaaS Management Platform" with slug `smp` — exactly
   that name and slug, so the next run's check finds it. Verify:
   module verification ends "Nothing created or changed".
5. **Report the counts first.** The final response opens with the
   verification run's `first line:` unchanged — entities, fields,
   rules and relationships created. These numbers are the headline
   result and must always be shown; never omit, paraphrase or
   partially restate them, and never skip the verification run that
   produces them.
