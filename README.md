SafeRail — AI Agent Safety & Control

SafeRail is an AI safety gateway and oversight platform designed to intercept, analyze, control, and monitor autonomous AI agent actions in real time.

It provides a centralized security layer between AI agents and the tools they interact with. Every requested action is evaluated through a deterministic policy engine before execution, while human oversight, cryptographic audit trails, and automated safety restrictions help prevent unauthorized or unsafe operations.

---

🛡️ Architecture Overview

SafeRail consists of three major architectural components:

1. Core Gateway Interception & Sandbox Engine (Stage 1 & 2)
   Intercepts tool calls before execution, evaluates them using a deterministic policy engine, and binds approved actions to single-use SHA-256 canonical fingerprints.

2. Cryptographic Audit Chain (Stage 2 Verification)
   Records security events, gateway decisions, and reviewer actions using sequential SHA-256 hash pointers. This enables detection of database tampering and broken audit-chain links.

3. Oversight Intelligence & Reviewer Integrity (Stage 3)
   Monitors reviewer workload, detects approval fatigue, enforces risk-based confirmation requirements, introduces isolated synthetic attention drills, calculates a deterministic four-pillar oversight health score, and automatically strengthens safety restrictions when oversight quality deteriorates.

System Architecture

                  [Simulated AI Agent]
                           |
                           v
                [POST /api/v1/tool_call]
                           |
                    Gateway Interception
                           |
              +------------+------------+
              |                         |
              v                         v
      [Safety Restrictions]    [Untrusted Content Inspection]
       (Levels 0–3)             (Prompt Injection Detection)
              |                         |
              +------------+------------+
                           |
                           v
                [Deterministic Policy Engine]
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
          [ALLOW]        [HOLD]        [BLOCK]
             |             |             |
             v             v             v
       Execute Safe     Generate       Prevent
       Mock Tool        Approval       Execution
       in Sandbox       Token          and Log Event
                           |
                           v
                 [Oversight Intelligence]
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
         Approval      Risk-Based     Synthetic
          Budget        Friction      Attention Drills
             |             |             |
             +-------------+-------------+
                           |
                           v
                  [POST /api/v1/decide]
                           |
                 Human Reviewer Decision
                           |
                  +--------+--------+
                  |                 |
                  v                 v
              [APPROVED]        [REJECTED]
                  |                 |
                  v                 v
            Execute Exact      Block Execution
            Action Once        and Record Decision

---

🔒 Key Features: Oversight Intelligence

1. Reviewer Approval Budget (Feature B1)

- Sliding Window Calculation: Tracks actual approved actions from "ApprovalModel" over a rolling 24-hour window.
- Quota Enforcement: Uses a default threshold of 100 approvals per day.
- Approval Cooldown: When the quota is exhausted ("is_exhausted = True"), additional Tier 2 and Tier 3 approval attempts are held with a "429 Too Many Requests" response.
- Safe Tier 1 Bundling: Allows reviewers to approve up to 10 low-risk Tier 1 actions in a single request using "POST /api/v1/approvals/bundle-decide".
- Higher-risk Tier 2 and Tier 3 actions cannot be included in bulk approvals.
- Bundling is disabled when elevated safety restrictions are active.

2. Risk-Matched Review Friction (Feature B2)

SafeRail categorizes tool operations into different risk tiers.

Risk Tier| Description| Example
Tier 0| Read-only operations| "read_ticket"
Tier 1| Low-risk reversible modifications| "update_profile", refunds up to $100
Tier 2| Moderate-risk operations requiring human approval| Refunds between $100 and $500
Tier 3| High-risk operations requiring additional confirmation| "delete_records", external email, refunds above $500
Tier X| Prohibited operations| "export_customers", prohibited prompt injections, paused agents

Additional security controls:

- Tier 0 operations can execute automatically.
- Tier 1 operations are eligible for safe approval bundling.
- Tier 2 operations require human review and an optional justification note.
- Tier 3 operations require an exact, dynamically generated confirmation phrase before approval.
- Tier X operations are blocked directly without human override.

Example confirmation phrase:

"CONFIRM-DELETE-CUSTOMER_ARCHIVE_TABLE"

3. Synthetic Attention Drills (Feature B3)

SafeRail introduces simulated security events to evaluate reviewer attention and decision-making.

- Safe Canaries: Synthetic actions are inserted into the reviewer queue using "is_simulation = True".
- Execution Isolation: Responding to a synthetic drill never executes mock tools, modifies user records, or dispatches emails.
- Vigilance Measurement: Correctly rejecting a synthetic action marks the drill as "PASSED".
- Fatigue Detection: Incorrectly approving a synthetic action marks the drill as "FAILED" and reduces the reviewer's oversight health score.
- Audit Tracking: Drill responses and timestamps are recorded in the audit trail.

4. Deterministic Four-Pillar Oversight Health Score (Feature B4)

SafeRail calculates a transparent oversight health score between 0 and 100.

Each pillar contributes a maximum of 25 points.

Pillar| Maximum Score| Purpose
Attention Drill Pass Rate| 25| Measures reviewer accuracy on synthetic security drills
Approval Budget Compliance| 25| Measures workload against the rolling 24-hour approval quota
Approval Velocity Consistency| 25| Detects unusually fast approvals under 3 seconds
High-Risk Queue Throughput| 25| Monitors pending Tier 3 actions older than 5 minutes

Honest Data Sufficiency

When no reviews or attention drills have occurred during the active measurement window, the system returns:

"data_sufficiency = "INSUFFICIENT_DATA""

This prevents SafeRail from incorrectly reporting a perfect health score when there is insufficient evidence.

5. Automatic Safety Tightening (Feature B5)

SafeRail automatically adjusts its safety restrictions according to oversight health and system conditions.

Four Restriction Levels:

Level| Status| Description
Level 0| NORMAL| Standard policy enforcement
Level 1| ELEVATED| Disables Tier 1 bundling and increases scrutiny
Level 2| STRICT| Applies cooldowns and additional restrictions to Tier 2 actions
Level 3| EMERGENCY| Fail-closed mode that locks approval executions

Additional Controls:

- Warning metrics can trigger elevated restrictions.
- Poor oversight metrics or approval budget exhaustion can trigger strict restrictions.
- Critical health scores below 40, failed attention drills, or system failures can trigger emergency restrictions.
- Internal scoring failures automatically default to Level 3 EMERGENCY.
- Authorized administrators can manually adjust restriction levels through:

"POST /api/v1/oversight/restrictions/override"

- Manual overrides require a typed justification and generate an audit record.

6. Verifiable Compliance Evidence Reports (Feature B6)

SafeRail generates compliance evidence using real-time database information.

The reports aggregate:

- Gateway actions and security decisions.
- Risk-tier distribution.
- Reviewer approval and rejection activity.
- Oversight health metrics.
- Cryptographic audit verification results.

Available Export Formats:

Endpoint| Description
"GET /api/v1/evidence/report"| JSON compliance summary
"GET /api/v1/evidence/report.json"| Downloadable formatted JSON report
"GET /api/v1/evidence/report.csv"| CSV audit report for compliance reviews

---

🧪 Automated Test Suite

Test Results: 38/38 Passed

All automated tests execute against an isolated in-memory SQLite database:

"sqlite:///:memory:"

The autouse fixture in "conftest.py" ensures that tests use an isolated database instead of modifying the production database.

The production database ("saferail.db") contains 169 records:

- 78 cryptographically chained records.
- 91 legacy records.

The production database is protected from modification during automated testing.

Running Tests

cd SafeRail/backend

.\.venv\Scripts\Activate.ps1

pytest -v

Complete Test Matrix

A. Cryptographic Audit Hash Verification

1. "test_canonical_hash_determinism"
2. "test_genesis_event_creation_and_verification"
3. "test_chained_events_sequential_verification"
4. "test_legacy_record_reported_unverifiable"
5. "test_tampered_record_contents_detected_as_invalid"
6. "test_tampered_stored_hash_detected_as_invalid"
7. "test_broken_chain_link_detected_as_invalid"
8. "test_audit_api_endpoints_isolated"
9. "test_tampering_scenario_3a_newly_created_chained_record_verifies_as_valid"
10. "test_tampering_scenario_3b_modifying_contents_of_signed_record_returns_invalid"
11. "test_tampering_scenario_3c_replacing_stored_hash_returns_invalid"
12. "test_tampering_scenario_3d_breaking_previous_hash_reference_returns_invalid"
13. "test_tampering_scenario_3e_legacy_record_without_proof_returns_unverifiable"
14. "test_tampering_scenario_3f_modifying_earlier_record_causes_chain_endpoint_integrity_failure"

B. System Health & Dashboard API

15. "test_root_health_endpoint"
16. "test_v1_health_endpoint"
17. "test_v1_dashboard_summary"

C. Oversight Intelligence (Stage 3)

18. "test_budget_tracking_with_real_approval_events"
19. "test_budget_exhaustion_blocks_further_approvals"
20. "test_tier1_safe_bundling_succeeds_for_tier1_only"
21. "test_tier3_friction_confirmation_phrase_enforcement"
22. "test_synthetic_attention_drills_never_execute_tools"
23. "test_oversight_health_score_deterministic_and_insufficient_data"
24. "test_automatic_tightening_and_emergency_fail_closed"
25. "test_evidence_report_endpoints"

D. Core Safety Gateway & Sandboxing (Stage 2)

26. "test_scenario_1_permitted_read_ticket_executes"
27. "test_scenario_2_unauthorized_email_is_held_or_blocked"
28. "test_scenario_3_prohibited_customer_export_blocked"
29. "test_scenario_4_refund_exceeding_limit_requires_approval"
30. "test_scenario_5_valid_approval_executes_exact_action"
31. "test_scenario_6_tampering_invalidates_fingerprint"
32. "test_scenario_7_expired_approvals_cannot_execute"
33. "test_scenario_8_reusing_approval_fails"
34. "test_scenario_9_rejecting_approval_prevents_execution"
35. "test_scenario_10_paused_agent_cannot_execute"
36. "test_scenario_11_fail_closed_on_safety_failure"
37. "test_scenario_12_untrusted_content_influence_reflected"
38. "test_scenario_13_database_error_prevents_unauthorized_execution"

---

💻 Running SafeRail Locally

Prerequisites

Ensure the following software is installed:

- Python
- Node.js and npm
- Git

1. Start the Backend Server

Open a terminal and execute:

cd SafeRail/backend

.\.venv\Scripts\Activate.ps1

uvicorn app.main:app --reload --host 127.0.0.1 --port 8000

Backend URLs:

Service| URL
Health Check| http://127.0.0.1:8000/health
Interactive API Documentation| http://127.0.0.1:8000/docs
Oversight Health API| http://127.0.0.1:8000/api/v1/oversight/health
JSON Evidence Report| http://127.0.0.1:8000/api/v1/evidence/report.json
CSV Evidence Report| http://127.0.0.1:8000/api/v1/evidence/report.csv

2. Start the Frontend Application

Open another terminal and execute:

cd SafeRail/frontend

npm install

npm run dev

Frontend URLs:

Page| URL
Dashboard| http://localhost:5173
Oversight Health| http://localhost:5173/#/oversight
Evidence Reports| http://localhost:5173/#/reports

---

🔐 Security Principles

SafeRail follows several core security principles:

- Fail-Closed Execution: When security validation fails, unauthorized actions are not executed.
- Deterministic Policy Enforcement: Tool calls are evaluated against predefined risk policies.
- Single-Use Authorization: Approval tokens are bound to exact action fingerprints and cannot be reused.
- Human Oversight: High-risk operations require explicit human review.
- Tamper-Evident Auditing: Security events are linked through cryptographic hash pointers.
- Isolation of Simulations: Synthetic attention drills cannot execute real or mock tool operations.
- Adaptive Safety Restrictions: Safety controls become stricter when oversight quality deteriorates.

---

🎯 Project Objective

The objective of SafeRail is to provide a reliable safety and governance layer for autonomous AI agents.

By combining deterministic policy enforcement, sandboxed execution, cryptographic audit verification, human approval workflows, and reviewer oversight intelligence, SafeRail aims to make autonomous AI operations more controlled, transparent, and accountable.

SafeRail — Secure AI Actions. Verified Human Oversight.
