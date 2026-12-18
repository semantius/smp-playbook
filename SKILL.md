---
name: smp-playbook
description: >-
  Build a free SaaS Management Platform (SMP) module on Semantius. Use for
  requests to build a SMP, saas management, shadow it or saas license
  management system, in any wording. Typical entities: SaaS Application,
  Vendor, Contract, License, License Assignment, Renewal. Agent-first system
  of record: entities, relationships, roles, permissions, rules and business
  logic, from a data model driven by metadata.
dependencies:
  - use-semantius
---

# SMP Playbook

Build my SaaS Management Platform (SMP) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on your instance is unknown until the
module-exists check below. If it exists, extend it; if not, build it new:

> "I'm looking for a way to see every SaaS app our company pays for, cut wasted
> licenses, and never miss a renewal. Build my SaaS Management Platform (SMP)
> module with Semantius."

Entities: the module's entity list and the scope when every
recommended answer is taken, adjusted only by naming rules and by
deduplication against your instance:
SaaS Application, Vendor, Contract, License, License Assignment, Renewal.

Similar products: Zylo, Flexera One, ServiceNow, Torii, BetterCloud.

Notes (modeling facts the build applies):
- Renewal dates are computed from Contract dates, not entered.

Requirements, checked first in step 1. Nothing is built before
they are met, and anything missing is offered together, not one
surprise at a time: a Semantius instance, the use-semantius skill,
the Semantius CLI, and Bun. npx skills is optional: it keeps both
skills updated and counted. Tell the user this list up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking environment and updating skills...". This can take ten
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
   Exact hit: extend that module, never rebuild. Overlap: judge it
   yourself; generic entities prove nothing, domain entities suggest
   this domain under another name: extend that module instead of
   building a twin. Inspect
   existing entities (users, departments, people) and reuse via
   use-semantius deduplication.
3. **Decisions.** The entities above decide the scope; fields,
   lifecycle states, who takes each step, lists and the instance
   comparison are left to use-semantius. Ask only the decisions. Do not present entities,
   relationships, states, cardinalities or roles; use-semantius
   shows the entity list once, before anything is created. First
   read the initial request against the decisions below: a decision
   the request already answers, in either direction, is taken as
   answered and is not asked again. Then ask upfront, counting only
   the decisions still open and naming the ones taken from the
   request: "There are N decisions where implementations diverge.
   Take the recommended options, or decide each yourself? We
   recommend deciding: the tailored model fits better." If the
   request answered all 6, ask nothing. A reply that takes the
   recommended options, or no reply at all, applies every
   recommended answer to the open decisions. Deciding = one
   decision per message, in list order: the question, the facts
   behind it, and its lettered options in the same message, then
   wait for the answer before the next. Never present all
   decisions at once and never ask for reply codes like 1a 2b;
   each question carries its own context, because facts shown
   earlier are lost by the time the question is read. The
   decisions are the scope: after them, no second scope
   question, in particular no all-entities versus
   core-entities split; that re-decides what the answers
   already decided. The list:
   1. Track shadow IT (applications employees use without approval), or
      sanctioned applications only?
      Facts: All five researched products detect shadow IT as a status or
         discovery state on the application, never as its own entity.
      a. Sanctioned only (recommended, unless the prompt asks for shadow
         IT) → no entity added; SaaS Application carries no discovery
         status
      b. Track shadow IT → no entity added; SaaS Application gains a
         discovery status (discovered, sanctioned, rejected)
   2. App catalog with employee access requests and approvals, or IT-managed
      inventory only?
      Facts: App catalog with access requests is real in Zylo, Torii and
         BetterCloud; Flexera One and ServiceNow lean IT-managed.
      a. IT-managed only (recommended, unless the prompt asks for a
         catalog) → no entity added
      b. App catalog → adds App Catalog Listing and Access Request
   3. Per-user seat records, or seat counts only on License?
      Facts: License Assignment is a per-user seat record in all five:
         license holder, seat, allocation, user access.
      a. Per-user seat records (recommended) → License Assignment stays;
         one row per user holding a seat, usage and reclaim tracked per
         person
      b. Seat counts only → removes License Assignment; License carries
         seats bought, assigned and unused as counts
   4. Workflows, alerts and optimization recommendations as entities, or
      platform Tasks?
      Facts: Workflows, alerts and recommendations exist in all five as
         product features, not as records the user maintains.
      a. Platform Tasks (recommended) → no entity added
      b. Own entities → adds Automation Workflow, SaaS Alert and
         Optimization Recommendation
   5. Track AI and consumption-based spend beside seat licenses?
      Facts: AI and consumption spend sits beside seat licenses in the newer
         products; classic SMPs count seats only.
      a. No (recommended, unless the prompt asks) → no entity added
      b. Yes → no entity added; usage and cost fields on SaaS Application
   6. Vendor as its own entity, or a name on the application?
      Facts: Vendor is weak everywhere: Suppliers, a field,
         Company/Publisher, Application Owner. Keeping it is a modeling
         choice, not market evidence.
      a. Vendor entity (recommended) → Vendor stays in the entity list
      b. Name on the application → removes Vendor; vendor name and owner
         fields on SaaS Application
4. **Build** per use-semantius, as module
   "SaaS Management Platform" with slug `smp`, exactly
   that name and slug, so the next run's check finds it. The
   entity list above, adjusted by the decision answers, is the
   decided scope: hand it over as decided, and confirm it with
   the user as yes, or add, drop or rename. Never ask
   all-entities versus core-entities; that re-decides scope the
   user already settled. Verify: module verification ends
   "Nothing created or changed".
5. **Report the counts first.** The final response opens with the
   verification run's `first line:` unchanged: entities, fields,
   rules and relationships created. These numbers are the headline
   result and must always be shown; never omit, paraphrase or
   partially restate them, and never skip the verification run that
   produces them.
