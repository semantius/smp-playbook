---
name: smp-playbook
description: >-
  Build a free SaaS Management Platform (SMP) module on Semantius. Use for
  requests to build a SMP, saas management, shadow it or saas license
  management system, in any wording. Typical entities: Department, Employee,
  Integration, SaaS Application, Vendor, Contract, Renewal, Application Usage,
  License, Optimization Opportunity, Access Policy, Access Request, Access
  Review, Access Review Item, Application Account, Application Budget,
  Software Expense, Contract Line Item, License Assignment. Agent-first system
  of record: entities, relationships, roles, permissions, rules and business
  logic, from a data model driven by metadata.
---

# SMP Playbook

Build a SaaS Management Platform (SMP) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new. The user's request, in domain-name-only form:

> "Build my SaaS Management Platform (SMP) module with Semantius."

Features. The core feature is always included. Common features
are included in the common setup. Also available features are
included only when the user chooses them in the questionnaire.
Every entity, list and platform label belongs to exactly one
feature, adjusted only by naming rules and by deduplication
against the user's instance. A conditional entity belongs to its
feature and is created only when the named modeling answer is
chosen.

**Core:**

- SaaS application inventory. Entities: Department, Employee, Integration,
  SaaS Application, Vendor. Conditional entities: Application Ownership (only
  when modeling question 3 answer b is chosen). Lists: Application Category,
  Discovery Source.

**Common:**

- Contracts and renewals. Entities: Contract, Renewal. Conditional entities:
  Contract Line Item (only when modeling question 1 answer a is chosen).
- License and usage optimization. Entities: Application Usage, License,
  Optimization Opportunity. Conditional entities: License Assignment (only
  when modeling question 2 answer a is chosen), License Reclaim Rule Template
  (only when modeling question 4 answer b is chosen).
- Access requests, provisioning and reviews. Entities: Access Policy, Access
  Request, Access Review, Access Review Item, Application Account.
- SaaS spend management. Entities: Application Budget, Software Expense.

**Also available:**

- Security and compliance reviews. Entities: Compliance Certification, Risk
  Finding, Security Review.
- Software requests and approvals. Entities: Approval Step, Software
  Request.

Similar products: BetterCloud, Torii, Zluri, 1Password SaaS Manager, Zylo.

**Notes (modeling facts the build applies):**

- SaaS Application is one entity for discovered and sanctioned applications,
  with sanction status and discovery source on the application.
- Employee access to a SaaS Application goes through Application Account,
  which carries role, status, and created and last login dates.
- Subscription terms sit on Contract in the common setup.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `smp` ("SaaS Management Platform") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common answers.** The features above and the
   modeling questions below decide the scope. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Do not present entities,
   relationships, states, cardinalities or roles before this step.
   The companion skill shows the decided entity list once, before
   anything is created.

   First read the initial request against the features and modeling
   questions below. A feature or modeling choice the request already
   answers, in either direction, is taken as answered and is not asked
   again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common answers now."

   If the user chooses the common answers, or gives no preference, include
   the core feature and the common features (Contracts and renewals, License
   and usage optimization, Access requests, provisioning and reviews, SaaS
   spend management), apply any feature choices already named in the
   request, and use the default modeling answers for included features. Also
   available features (Security and compliance reviews, Software requests
   and approvals) are included only when the request or questionnaire
   chooses them.

   If the user chooses the questionnaire, ask one bundled optional-features
   question listing the common features and the also available features. The
   core feature is always included. Ask which optional features to add or
   remove, and take the answer in one reply. An included feature brings all
   its entities, lists and platform labels. Its conditional entities are
   created only when the named modeling answer is chosen. A feature that is
   not included brings none of them.

   Then ask the modeling questions below one per message, in list order: the
   question, the facts behind it, and its lettered answers in the same
   message, then wait for the answer before the next. Skip a modeling
   question when its feature was not included. Never ask for reply codes.

   **Modeling question 1: Does Contract link directly to SaaS Application,
   or through Contract Line Item?**

   Facts: Through Contract Line Item in 3 of 5, settled in 2 of those, with
   Zylo, 1Password SaaS Manager and Zluri as evidence. Direct in 2, with
   Torii as evidence in one checked case.

   - **a.** Through Contract Line Item, which carries quantity, price and
     term per application (common answer, default) → adds Contract Line Item
   - **b.** Directly to SaaS Application → no Contract Line Item; amounts
     and quantities sit on Contract

   **Modeling question 2: Does Employee hold a license directly, or through
   License Assignment?**

   Facts: Through License Assignment in 4 of 5 runs, settled in 2 of those
   runs, with Zylo, Zluri and 1Password SaaS Manager as evidence. Direct in
   1 run, with no vendor evidence checked for that answer.

   - **a.** Through License Assignment, which carries assigned date, status
     and last activity (common answer, default) → adds License Assignment
   - **b.** Directly → no License Assignment; License links directly to each
     Employee holding a seat, with no assignment history

   **Modeling question 3: Does SaaS Application link directly to its owner,
   or through Application Ownership?**

   Facts: Direct in all 5 runs. Torii, Zluri and Zylo are the checked
   evidence for a direct owner link.

   - **a.** Directly to its owner Employee and owning Department (common
     answer, default) → no Application Ownership; current owner only
   - **b.** Through Application Ownership, which carries owner role, start
     and end dates → adds Application Ownership

   **Modeling question 4: Where are license reclaim and inactivity
   thresholds defined?**

   Facts: Defined once in all 5 runs, with no vendor evidence checked for
   this question. Templates by application category and a threshold for each
   application are the other answers the runs found.

   - **a.** Once for all applications (common answer, default) → one
     threshold rule for every License, no template entity
   - **b.** In a template picked by application category → adds License
     Reclaim Rule Template
   - **c.** Separately for each application → each SaaS Application carries
     its own threshold, no template entity

   After the questionnaire or common answers, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "SaaS Management Platform" with slug `smp`, exactly
   that name and slug, so the next run's check finds it. The
   decided entity list, adjusted by the modeling answers, is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
