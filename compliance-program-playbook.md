# Compliance Program Playbook

Compliance programs - SOX, PCI-DSS, HIPAA, FedRAMP, SOC 2, and similar - have a structure that looks unfamiliar to TPMs coming from feature delivery work. The deliverable is a body of evidence that satisfies an external auditor that a set of controls operate as designed. This playbook covers how to run that kind of program from initial assessment through audit close.

Written from taking over a SOC 2 Type I already under way and carrying it to a signed report, then running the Type II window to a delivered attestation with no exceptions, recovering a stalled HIPAA effort, and, on a cryptography program, cutting the services that needed audit evidence from 49 to 5.

For plain-English summaries of what each framework actually requires, see the [Compliance Framework Reference](compliance-framework-reference.md). This document covers how to run the program itself, not what any single framework says.

---

## Step 1: Initial Assessment

Before a compliance program has a charter, someone has to determine what it's actually on the hook for. That's usually a joint effort between the TPM and GRC (Governance, Risk, and Compliance), not something either owns alone.

### Questions to answer at assessment

**Which framework, and why now?**
A new framework requirement usually has a trigger - a new customer contract, a market expansion, a regulatory change, a prior audit finding. Know the trigger. It usually sets the real deadline, which is rarely negotiable the way a feature deadline is.

**What is already in place?**
Most organizations are not starting from zero. Existing controls from other frameworks often satisfy part of a new one. A gap assessment against the specific framework's control list - not a general security review - is the right starting point.

**Are AI systems or AI vendors in scope?**
An AI feature that touches regulated data, or an AI vendor that processes it, brings the same control questions as any other system plus new ones (see the EU AI Act in the [Compliance Framework Reference](compliance-framework-reference.md), the [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework), and [ISO/IEC 42001](https://www.iso.org/standard/42001)). Ask at assessment, not after launch.

**Who is the framework owner on the GRC side?**
Every framework needs a named GRC owner who understands its specific control language and audit expectations. The TPM runs the program. GRC owns the framework interpretation. Conflating these roles is a common failure mode.

**What is the audit type and cadence?**
Some assessments are point-in-time (a SOC 2 Type I report, which tests control design as of one date). Others cover a period or never stop (SOC 2 Type II, annual PCI validation, FedRAMP, which requires continuous monitoring after authorization). This changes how the program is structured - a point-in-time push looks different from a program that has to sustain evidence collection indefinitely. Most programs that start as a point-in-time push turn into the second kind.

### How the scope came down

On one audit, 49 services started out needing evidence collection, and that came down to 5. No single change did it. It came from looking at everything that could shrink the scope:

- **Limit the scope to real exposure.** Start from where regulated data actually lives and who can reach it, not from every service that sits nearby.
- **Use the environment you are in.** Sometimes the platform or framework a service runs inside already provides the protection, and the evidence belongs at that level.
- **Reframe the question.** Where the data is, and what counts as in or out of the environment, decides what is in scope. Getting that framing right removes services cleanly.
- **Reduce the data.** Some services were keeping data they did not need. Stop keeping it and they drop out of scope.
- **Add a control** where removing the data is not possible.
- **Look again at what was assumed.** Often someone decided a service was in scope without looking closely. A careful second look moves it out.

Each service removed from scope is one less body of evidence to collect, every audit cycle.

### Assessment checklist

| Item | Owner | Done? |
|------|-------|-------|
| Framework and trigger identified | GRC | |
| Gap assessment against control list completed | GRC + Security | |
| GRC framework owner named | GRC Lead | |
| Audit type and cadence confirmed | GRC | |
| Hard deadline (if any) documented | GRC + Legal | |
| TPM assigned | TPM Lead | |

---

## Step 2: Control Mapping

Frameworks are expressed as control requirements, not engineering tasks. The core work of standing up the program is translating each control into something a team can actually build or operate.

### Control mapping process

1. **List every required control** from the framework, using GRC's interpretation as the source of truth.
2. **Map each control to an existing capability, a gap, or a partial gap.** Be specific - "access control" as a category isn't useful; "quarterly access reviews for production database access" is.
3. **Assign an engineering or process owner per gap.** Same principle as vulnerability remediation - ownership at the level of a specific person, not a team name.
4. **Identify controls that are process, not technical.** Some controls are satisfied by a documented procedure and evidence that it's followed, not by an engineering build. Do not assign these to engineering by default.
5. **Map across frameworks, not just within one.** An access review, an encryption configuration, or a change approval usually satisfies a control in SOX, SOC 2, PCI, ISO/IEC 27001, and FedRAMP at once. Keep one common control set, map each framework's requirements to it, and collect the evidence once. The second framework should cost a fraction of the first.

### Control tracking table

| Control ID | Requirement | Current State | Owner | Target Date | Evidence Type |
|-----------|-------------|---------------|-------|-------------|---------------|
| Example | Encryption of data at rest | Partial - 60% of services | Eng Lead | Q3 | Config scan + attestation |
| Example | Quarterly access review | Not in place | IT Ops | Q2 | Review log + sign-off |

A control mapping spreadsheet with fifty rows and no owner column is a document, not a program.

---

## Step 3: Evidence Collection

Evidence is what turns "we do this" into something an auditor will accept. Most compliance programs that run late are late because evidence collection was treated as an afterthought instead of a workstream with its own owner and deadlines.

### What counts as evidence

Varies by framework and control, but generally falls into a few categories:

- **Configuration evidence** - automated scans or exports showing a system is configured as required. Screenshots are the fallback, not the standard: they show one moment and are easy to question
- **Log evidence** - records showing a control operated over time (access logs, review logs, approval logs)
- **Attestation** - a named individual formally confirming a process was followed
- **Policy documentation** - the written policy that a control is meant to enforce

### Evidence discipline

Decide the evidence standard for each control before the audit window opens, not during it. Auditors reject evidence that's inconsistent, undated, or missing a clear chain from the control requirement to the artifact. Build evidence collection into the operational rhythm of the teams doing the work - quarterly access reviews should produce their own evidence automatically, not require a scramble two weeks before the audit.

**Move toward continuous, automated collection.** Where a control can be checked by a system (cloud configuration, encryption settings, MFA enrollment, patch levels), pull the evidence on a schedule into a central store with timestamps. That turns evidence from an audit-season project into a by-product of operations, and it shows drift between audits instead of at them.

### Common evidence failure modes

- Evidence exists but isn't dated, so it can't prove the control operated during the audit period
- Evidence shows the control was configured once but not that it was checked or maintained
- Evidence is scattered across individual inboxes and chat threads instead of a central, auditable location

---

## Step 4: Working With GRC

GRC and the TPM function are often confused for each other, which causes friction. They are complementary, not overlapping.

| Function | Owns |
|----------|------|
| GRC | Framework interpretation, control requirements, audit relationship, risk acceptance authority |
| TPM | Program structure, cross-team coordination, delivery tracking, escalation, stakeholder communication |

**What GRC needs from the TPM:** a reliable view of where each control stands, early warning when a control owner is behind, and a single point of coordination instead of chasing a dozen engineering teams individually.

**What the TPM needs from GRC:** authoritative interpretation of ambiguous control language, and a clear answer on what evidence will actually satisfy the auditor - the TPM shouldn't be guessing at compliance interpretation.

---

## Step 5: Pre-Audit Readiness

### Readiness review, before the auditor shows up

Run an internal readiness review at least one full cycle before the real audit, especially for a first-time framework. Treat it exactly like the real audit: pull evidence, walk through control by control, and find gaps while there's still time to close them.

### Readiness checklist

| Item | Owner |
|------|-------|
| Every control has current, dated evidence | Control owners |
| Evidence is centrally located and accessible to the audit team | TPM |
| Any open gaps have a remediation plan with a date before the audit | Control owners |
| Key personnel are briefed on what auditors typically ask | GRC |
| Escalation path defined for anything discovered during the audit itself | TPM + GRC |

---

## Step 6: During the Audit

**Route all auditor requests through a single point of contact.** Usually GRC, sometimes the TPM. Individual engineers responding directly to ad hoc auditor requests leads to inconsistent answers and scope creep in what the auditor decides to look at.

**Track every request and every response.** A simple log - what was asked, who answered, what was provided, when - prevents the same request from being answered twice with different information.

**Don't guess.** If a control owner doesn't know the answer to an auditor's question, get back to them with a confirmed answer rather than speculating in the room.

---

## Step 7: Audit Findings and Close-Out

Findings from the audit itself are handled differently depending on severity and whether they threaten the outcome: a clean SOC 2 opinion (an attestation, not a certification), an ISO certificate, or an authorization.

### Finding response

| Finding Type | Response |
|-------------|----------|
| Minor - does not threaten the outcome | Remediation plan with date, tracked to close |
| Major - threatens the outcome (a qualified opinion, a nonconformity that blocks certification) | Immediate escalation to executive sponsor, expedited remediation |
| Observation - not a formal finding but noted | Document response, no formal remediation required unless recurring |

### Close-out

The report, certificate or audit sign-off isn't the end of the program if the framework requires ongoing compliance (as most do). At close-out:

- Document what evidence collection needs to become steady-state operations rather than a program activity
- Transfer control ownership from the program to whoever will maintain it long-term
- Set the calendar for the next audit cycle now, not when it's six weeks away
- Capture the lessons learned from this cycle, so the next one starts from them

A compliance program that ends at the report and has no owner for the next cycle will be starting from scratch again next year.

---

*Version 1.1. Last reviewed September 2026. Propose changes via pull request.*

*Part of the [ChefPlex TPM portfolio](https://github.com/ChefPlex/tpm-templates/blob/main/PORTFOLIO-GUIDE.md). Maintained by [Eric White](https://www.linkedin.com/in/edwhite). Licensed under [CC BY 4.0](LICENSE).*
