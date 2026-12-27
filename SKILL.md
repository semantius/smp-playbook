---
name: smp-playbook
description: >-
  Build a free SaaS Management Platform (SMP) module on Semantius. Use for
  requests to build an SMP, saas management, shadow it or saas license
  management system, in any wording. Typical entities: Applications,
  Departments, Employees, Vendors, Contracts, Application Accounts, License
  Assignments, Licenses, Renewals, Discovered Applications, Access Removals,
  Offboardings, Spend Transactions, Access Requests, Usage Records, Access
  Grants, Onboardings, Application Owners. Agent-first system of record:
  entities, relationships, roles, permissions, rules and business logic, from
  a data model driven by metadata.
---

# SMP Playbook

Build a SaaS Management Platform (SMP) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Application inventory. Entities: Applications, Departments, Employees,
  Vendors. Enums: Application Category.
- Contracts. Entities: Contracts, Vendors. Enums: Contract Type.
- Application accounts. Entities: Application Accounts, Departments,
  Employees.
- License management. Entities: License Assignments, Licenses, Application
  Accounts, Employees.

**Common:**

- Renewals. Entities: Renewals, Contracts, Employees.
- Application discovery. Entities: Discovered Applications. Enums: Discovery
  Source.
- Employee offboarding access. Entities: Access Removals, Offboardings,
  Application Accounts, Employees, License Assignments.
- Spend tracking. Entities: Spend Transactions, Departments, Vendors. Enums:
  Payment Method.
- Access requests. Entities: Access Requests, Application Accounts,
  Employees.
- Usage tracking. Entities: Usage Records, Application Accounts, Employees.
- Employee onboarding access. Entities: Access Grants, Onboardings,
  Application Accounts, Employees.
- Several owners per application. Entities: Application Owners, Employees.
  Enums: Owner Role.

**Also available:**

- New software requests. Entities: Software Requests, Departments,
  Employees.
- Security reviews. Entities: Security Reviews, Vendors. Enums: Data Type,
  Risk Level.
- Access reviews. Entities: Access Review Items, Access Reviews, Application
  Accounts, Employees.
- License reclamation. Entities: License Reclamations, Application Accounts,
  Employees, License Assignments, Licenses, Usage Records.
- Vendor contacts. Entities: Vendor Contacts, Vendors.
- Contract line items. Entities: Contract Line Items, Contracts, Licenses.
- Access bundles. Entities: Access Bundle Items, Access Bundles, Access
  Grants, Departments, Employees, Onboardings.
- Application roles. Entities: Application Roles, Application Accounts.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Software budgets. Entities: Budgets, Departments, Spend Transactions.
- Data protection agreements. Entities: Data Protection Agreements,
  Vendors.
- Compliance certifications. Entities: Compliance Certifications, Vendors.
- Multi-step access approvals. Entities: Access Approvals, Access
  Requests, Approval Rules, Approval Steps, Employees, Software Requests.
- Savings opportunities. Entities: Savings Opportunities.
- Connected app permissions. Entities: Employees, OAuth Grants.
- Access request policies. Entities: Access Request Policies, Access
  Requests.
- Offboarding checklists per application. Entities: Access Removals,
  Employees, Offboarding Checklist Items, Offboardings.
- Access by group. Entities: Access Bundle Items, Access Bundles, Employee
  Group Members, Employee Groups, Employees.
- Application rationalization. Entities: Rationalization Candidates,
  Rationalization Reviews.
- Consumption tracking. Entities: Consumption Records, Contracts.
- Cost allocation. Entities: Cost Allocations, Departments, Spend
  Transactions.
- Invoices. Entities: Contracts, Invoices, Vendors.
- Job change access. Entities: Access Changes, Application Accounts,
  Employees, Job Changes.
- Non-human identities. Entities: Employees, Non-Human Identities.
- Application instances. Entities: Application Instances.
- Data types in applications. Entities: Application Data Types.
- Security questionnaires. Entities: Questionnaire Answers, Questionnaire
  Questions, Security Questionnaires.
- Application surveys. Entities: Application Surveys, Employees, Survey
  Responses.
- Purchase order tracking. Entities: Purchase Order Lines, Purchase
  Orders, Spend Transactions, Vendors.
- Vendor quotes. Entities: Renewals, Software Requests, Vendor Quotes,
  Vendors.
- Price benchmarks. Entities: Contracts, Price Benchmarks.
- Segregation of duties. Entities: Application Roles, Employees,
  Segregation of Duties Policies, Segregation of Duties Violations.
- Cost center allocation. Entities: Cost Allocations, Cost Centers, Spend
  Transactions.
- Questionnaire templates. Entities: Questionnaire Questions,
  Questionnaire Templates, Security Questionnaires.
- Several roles per account. Entities: App Role Assignments, Application
  Accounts, Application Roles.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Identity and access management (Employee Groups, Employees)
- Human resources (Cost Centers, Departments, Employees)
- Accounting and expense management (Cost Centers, Departments, Employees,
  Purchase Orders, Vendors)
- Procurement (Cost Centers, Departments, Purchase Orders, Vendors)
- IT service management (Departments, Employee Groups, Employees)
- Hardware asset management (Departments, Employees)
- Contract lifecycle management (Vendors)
- Third-party risk management (Vendors)
- Data loss prevention

Similar products: BetterCloud, Torii, Zluri, Zylo, 1Password SaaS Manager,
CloudEagle, Lumos.

**Notes (modeling facts the build applies):**

- Vendor records the signed date of its business associate agreement and of
  its privacy agreement (health privacy law, California privacy law).
- Application records whether it holds customer information (FTC Safeguards
  Rule).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- User and sign-in import from the identity provider (Application
  Accounts, Discovered Applications): Read people, applications and sign-ins
  from the company's single sign-on system on a schedule.
- License and usage import from apps (Application Accounts, License
  Assignments, Usage Records): Read accounts, licenses and last use from
  each connected application on a schedule.
- Employee import from the HR system (Departments, Employees): Read new,
  changed and leaving employees and their departments from the HR system.
- Payment import from finance systems (Spend Transactions): Read software
  payments from the accounting, expense and company card systems and match
  them to applications.
- Account creation and removal in apps (Access Grants, Access Removals,
  Application Accounts, License Assignments): Create, change or close the
  account in the application itself.
- Application profiles from a product catalog (Applications): Fill in
  vendor, category and security details of an application from a maintained
  outside catalog.
- Requests and approvals in chat (Access Requests): Let people ask for
  access and approve it inside Slack or Microsoft Teams.
- Contract reading (Contracts): Read dates, prices and terms out of an
  uploaded contract file and fill in the contract.
- Ticket exchange with the help desk (Access Removals, Access Requests):
  Open a ticket in the help desk for work that must be done by hand and read
  back its status.
- Browser-based app discovery (Discovered Applications, Usage Records):
  Use a browser extension to see which web applications employees open.
- Automatic reclaim of unused licenses (License Assignments, License
  Reclamations): Check for unused licenses on a schedule, ask the person,
  and remove or downgrade the license in the application.
- Blocking unapproved applications in the browser (Discovered
  Applications): Warn or stop employees in the browser when they open an
  application that is not approved.
- Market price comparison (Contracts, Renewals): Compare the price of a
  contract with prices other customers pay, from an outside price database.
- Contract import from other systems (Contracts): Bring in signed
  contracts from the contract or purchasing system.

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

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Software budgets, Data protection agreements, Compliance certifications,
   Multi-step access approvals, Savings opportunities and 21 more. Just ask
   if you want to see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Renewals, Application discovery,
   Employee offboarding access, Spend tracking, Access requests, Usage
   tracking, Employee onboarding access, Several owners per application),
   and apply any feature choices already named in the request. Also
   available features (New software requests, Security reviews, Access
   reviews, License reclamation, Vendor contacts, Contract line items,
   Access bundles, Application roles) are included only when the request or
   questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "SaaS Management Platform" with slug `smp`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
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

   Before that response, write `smp-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
