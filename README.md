# Federal Grant & Contribution Portal (`x_1904325_federa_0`)

An end-to-end **ServiceNow Scoped Application** built to modernize public-sector grant intake, automated risk tiering, SLA review tracking, and multi-tier approval workflows. Designed and architected in alignment with **ServiceNow Certified Application Developer (CAD)** best practices.

---

## Executive Summary & Business Problem
Public-sector grant and contribution programs often rely on manual intake spreadsheets, inconsistent eligibility checks, and delayed manager escalations. This application streamlines the full lifecycle from external applicant submission on the **Service Portal (`/sp`)** to automated routing, real-time risk assessment, audit-compliant decision enforcement, and executive pipeline reporting.

---

## Architecture & Technical Highlights

### 1. Data Model & Application Scope
* **Application Scope:** `x_1904325_federa_0` (Runtime Access Tracking: `Enforcing`)
* **Core Table:** `x_1904325_federa_0_grant_application` (extends `task`, auto-numbered `GRNT`)
* **Key Fields:** `status` (Draft, Submitted, Officer Review, Manager Approval, Approved, Rejected, Withdrawn), `applicant` (Reference to `sys_user`), `funding_stream` (One-Time / Ongoing), `requested_amount` (Currency), `criteria_passed` (Boolean), `project_justification`, `decision_reason`, `review_due_date` (Date/Time), and `risk_tier` (`low`, `medium`, `high`).
* **UI/UX:** Multi-section Form Design, custom Application Menu (`Federal Grant Portal`), and role-gated navigation modules.

### 2. Security & Least-Privilege Access Control
* **Custom Personas & Roles:**
  * `x_1904325_federa_0.external_applicant`: Submits applications via Service Portal and views own submissions.
  * `x_1904325_federa_0.grant_officer`: Reviews intake, evaluates eligibility criteria, and triggers risk calculations.
  * `x_1904325_federa_0.grant_manager`: Approves/rejects escalated high-value or high-risk applications.
* **Defense in Depth:** Table-level and field-level ACLs combined with a dedicated `client_callable_script_include` ACL restricting browser-side AJAX execution.

### 3. Client & Server Scripting (`GlideAjax`, Business Rules & UI Policies)
* **Client-Callable Script Include (`GrantRiskUtil`):** Extends `global.AbstractAjaxProcessor` to sanitize currency strings and classify financial risk (`> $50,000` = `high`, `>= $10,000` = `medium`, `< $10,000` = `low`).
* **Asynchronous `onChange` Client Script:** Uses `GlideAjax` and `getXMLAnswer()` on `requested_amount` to dynamically populate `risk_tier` in real time without blocking the UI thread.
* **Server-Side `Before` Business Rule:** Uses `GlideDateTime` to auto-calculate a 5-day `review_due_date` SLA upon entering review/approval, and enforces compliance via `current.setAbortAction(true)` if an application is approved or rejected without a `decision_reason`.
* **Dynamic UI Policy:** Enforces mandatory `decision_reason` on the client side when `status` is `approved` or `rejected` (`Reverse if false = true`).

### 4. Low-Code Workflow Automation & Self-Service Portal
* **Flow Designer (`Grant Application Intake & Routing`):** Triggers on submission (`status = submitted`), transitions records to `officer_review`, and automatically escalates applications exceeding `$50,000` or flagged as `high` risk to `manager_approval`.
* **Service Portal Record Producer (`Apply for Federal Grant`):** Exposes a clean 4-variable intake form on `/sp` with a server-side Producer Script mapping applicant metadata and initial submission state.

### 5. Analytics & Reporting
* **Scoped Pipeline Reporting:** Interactive Donut visualization (`Grant Applications by Status`) shared across stakeholders and surfaced via a role-restricted navigation module (`Applications by Status`).

---

## Live Demo & Testing Walkthrough
1. **External Intake:** Log in as `external_applicant` on `/sp`, open **Apply for Federal Grant**, and submit a request for `$65,000`.
2. **Automated Triage:** Verify Flow Designer routes the `GRNT` record directly to **Manager Approval** with **Risk Tier = High** and a **5-day SLA Review Due Date**.
3. **Real-Time Client Calculation:** Log in as `grant_officer`, adjust **Requested Amount** between `$5,000`, `$25,000`, and `$75,000`, and observe `GlideAjax` updating **Risk Tier** instantaneously.
4. **Compliance Guardrails:** Attempt to set **Status** to **Approved** with an empty **Decision Reason** to verify both UI Policy enforcement and server-side Business Rule `setAbortAction(true)` protection.

---

## Repository Structure
* `/update/` — Scoped application metadata, dictionaries, ACLs, Business Rules, Client Scripts, Script Includes, UI Policies, Flows, Record Producer, and Report definitions captured via ServiceNow Studio Source Control.
