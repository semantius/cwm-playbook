---
name: cwm-playbook
description: >-
  Build a free Contingent Workforce Management (CWM) module on Semantius. Use
  for requests to build a CWM, contingent worker, contractor timesheet or
  staffing supplier system, in any wording. Typical entities: Assignments,
  Contingent Workers, Departments, Job Titles, Locations, Suppliers, Supplier
  Contacts, Requisitions, Checklist Items, Contracts, Time Entries,
  Timesheets, Invoice Lines, Invoices, Worker Documents, Candidate
  Submissions, Candidates, Statements of Work. Agent-first system of record:
  entities, relationships, roles, permissions, rules and business logic, from
  a data model driven by metadata.
---

# CWM Playbook

Build a Contingent Workforce Management (CWM) module on the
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

- Assignments. Entities: Assignments, Contingent Workers, Departments, Job
  Titles, Locations. Enums: Assignment End Reason, Worker Type.
- Staffing suppliers. Entities: Suppliers, Supplier Contacts. Enums:
  Supplier Type.
- Requisitions. Entities: Requisitions, Departments, Job Titles, Locations.
  Enums: Requisition Reason.

**Common:**

- Onboarding checklists. Entities: Checklist Items.
- Contracts. Entities: Contracts, Suppliers. Enums: Contract Type.
- Timesheets. Entities: Time Entries, Timesheets. Enums: Rate Type.
- Invoices. Entities: Invoice Lines, Invoices, Suppliers, Timesheets.
- Worker documents. Entities: Worker Documents. Enums: Document Type.
- Candidate submissions. Entities: Candidate Submissions, Candidates,
  Requisitions, Suppliers. Enums: Rejection Reason.
- Statements of work. Entities: Statements of Work, Departments, Suppliers.

**Also available:**

- Checklist templates. Entities: Checklist Template Items, Checklist
  Templates, Checklist Items. Enums: Worker Type.
- Classification reviews. Entities: Classification Reviews.
- Assignment changes. Entities: Assignment Changes. Enums: Assignment Change
  Reason, Assignment Change Type.
- Offboarding checklists. Entities: Checklist Items.
- Background checks. Entities: Background Checks. Enums: Background Check
  Type.
- Requisition approvals. Entities: Requisition Approvals, Requisitions.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Access grants. Entities: Access Grants.
- Insurance certificates. Entities: Insurance Certificates, Suppliers.
- Rate cards. Entities: Job Titles, Locations, Rate Card Lines, Rate
  Cards, Suppliers.
- Worker evaluations. Entities: Worker Evaluations.
- SOW milestones. Entities: Milestones, Statements of Work.
- Cost center charging. Entities: Cost Centers.
- Purchase orders. Entities: Invoices, Purchase Orders, Suppliers.
- Requisition distribution. Entities: Requisition Distributions,
  Requisitions, Supplier Contacts, Suppliers.
- Interviews. Entities: Candidate Submissions, Candidates, Interviews,
  Requisitions.
- Issued equipment. Entities: Issued Equipment.
- Contract templates. Entities: Contract Templates, Contracts.
- Job templates. Entities: Job Templates, Job Titles, Requisitions.
- Labor budgets. Entities: Budgets, Departments.
- Worker training. Entities: Training Completions, Training Courses.
- Expense reports. Entities: Expense Items, Expense Reports.
- Supplier reviews. Entities: Supplier Reviews, Suppliers.
- Assignment rates. Entities: Assignment Rates.
- Compliance requirements. Entities: Compliance Requirements, Job Titles,
  Locations, Worker Documents.
- Policy acknowledgments. Entities: Policies, Policy Acknowledgments.
- Projects. Entities: Projects.
- Talent pools. Entities: Talent Pool Members, Talent Pools.
- Tenure policies. Entities: Tenure Policies.
- Worker skills. Entities: Skills, Worker Skills.
- Change orders. Entities: Change Orders, Statements of Work.
- Conversions to employee. Entities: Conversions, Suppliers.
- Approval rules. Entities: Approval Rules, Departments, Requisition
  Approvals, Requisitions.
- Classification questionnaires. Entities: Classification Answers,
  Classification Questions, Classification Reviews.
- Cost allocations. Entities: Cost Allocations, Cost Centers.
- Legal entities. Entities: Legal Entities.
- Project assignments. Entities: Project Assignments, Projects.
- Project time tracking. Entities: Projects, Time Entries, Timesheets.
- Invoice adjustments. Entities: Invoice Adjustments, Invoices.
- Requests for proposal. Entities: Requests for Proposal, Statements of
  Work, Supplier Proposals, Suppliers.
- Shift scheduling. Entities: Locations, Shift Assignments, Shifts.
- SOW fees. Entities: SOW Fees, Statements of Work.
- Contract amendments. Entities: Contract Amendments, Contracts.
- Overtime rules. Entities: Locations, Overtime Rules, Time Entries,
  Timesheets.
- SOW status updates. Entities: SOW Status Updates, Statements of Work.
- Supplier qualification. Entities: Supplier Qualifications, Suppliers.
- Worker absences. Entities: Worker Absences.
- Supplier distribution lists. Entities: Distribution List Suppliers,
  Distribution Lists, Requisitions, Suppliers.
- Worker incidents. Entities: Suppliers, Worker Incidents.
- Contract clauses. Entities: Contract Clause Uses, Contract Clauses,
  Contracts.
- Scored evaluations. Entities: Evaluation Criteria, Evaluation Scores,
  Worker Evaluations.
- Screening questions. Entities: Candidate Submissions, Candidates,
  Requisitions, Screening Answers, Screening Questions.
- Supplier improvement plans. Entities: Supplier Improvement Plans,
  Suppliers.
- Task codes. Entities: Task Codes, Time Entries, Timesheets.
- Rates by job category. Entities: Job Categories, Job Titles, Rate Card
  Lines, Rate Cards, Suppliers.
- System catalog. Entities: Access Grants, Systems.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Core HR (Cost Centers, Departments, Job Titles, Legal Entities,
  Locations, Policies, Skills)
- Employee recruiting (Departments, Job Titles, Locations, Skills)
- Accounts payable (Cost Centers, Departments, Legal Entities, Projects,
  Purchase Orders, Suppliers)
- Procurement (Cost Centers, Departments, Legal Entities, Locations,
  Purchase Orders, Suppliers)
- Identity and Access Management (Systems)
- Payroll and Employer of Record
- Workplace Safety (Locations)
- Background Screening

Similar products: Beeline, SAP Fieldglass, Deel, Workday VNDLY, Worksuite,
Conexis VMS, Pixid VMS Pro, WorkMarket, Worksome, Flextrack, SimpleVMS,
SimplifyVMS.

**Notes (modeling facts the build applies):**

- Contingent Worker records the taxpayer identification number of a
  contractor paid directly (tax reporting law).
- Contingent Worker records when a contractor was reported to the state
  (California contractor reporting law).
- Assignment records the supplier's confirmation that it verified the
  worker's work authorization (immigration law).
- Assignment records when the pay and benefits of comparable employees were
  given to the staffing agency (temporary labor law).
- Supplier records when its registration as a staffing agency was last
  checked (temporary labor law).
- Background Check records when the disclosure and the notices before and
  after an adverse decision were given (background check law).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Approved invoices to accounting (Invoice Lines, Invoices): Send approved
  invoices to the accounting system and take the payment status back.
- Electronic signature (Contracts, Statements of Work): Send a contract
  out for electronic signature and take back the signed copy.
- HR data sync (Contingent Workers, Departments, Locations): Take
  departments, locations and managers from the HR system and send worker
  data to it.
- Account provisioning (Access Grants, Assignments): Tell the identity
  system to open accounts at the start of an assignment and close them at
  its end.
- Scheduled invoice creation (Invoices, Timesheets): Create invoices from
  approved time and expenses by itself on a billing schedule.
- Contractor payments (Contingent Workers, Invoices): Pay approved
  contractor invoices through a payment service in the contractor's
  currency.
- Background check ordering (Background Checks): Order a check from the
  screening company and take back its status and result.
- Electronic filing of Form 1099 (Contingent Workers, Invoices): Send the
  yearly Form 1099-NEC data to the IRS and the contractor.
- Hours from time clocks (Time Entries, Timesheets): Take worked hours
  from a time clock or the agency's time system.
- Candidate matching (Candidate Submissions, Requisitions): Read resumes
  and rank candidates or known workers against a requisition.
- Purchase orders from the purchasing system (Purchase Orders): Take
  purchase orders and their remaining amount from the purchasing system.
- Tax ID verification (Worker Documents): Check a contractor's name and
  taxpayer identification number against IRS data.
- Requests to job boards and marketplaces (Requisitions): Post a request
  to a career site, job board or freelancer marketplace and bring applicants
  in.
- Contractor insurance purchase (Contingent Workers, Insurance
  Certificates): Let an independent contractor buy the required insurance
  from a partner and take the policy back.
- Identity verification (Contingent Workers): Confirm through an identity
  service that the worker is the person they claim to be.
- Market rate data (Rate Cards, Requisitions): Bring in market rates for a
  job and location from a data provider.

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
   `cwm` ("Contingent Workforce Management") already exists. It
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
   Access grants, Insurance certificates, Rate cards, Worker evaluations,
   SOW milestones and 44 more. Just ask if you want to see the full list."
   This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Onboarding checklists, Contracts,
   Timesheets, Invoices, Worker documents, Candidate submissions, Statements
   of work), and apply any feature choices already named in the request.
   Also available features (Checklist templates, Classification reviews,
   Assignment changes, Offboarding checklists, Background checks,
   Requisition approvals) are included only when the request or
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
   "Contingent Workforce Management" with slug `cwm`, exactly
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

   Before that response, write `cwm-automations-requirements.md` with the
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
