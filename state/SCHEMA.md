# state/state.json schema

Memory of the routine between runs, committed on branch `agent/state`. Written once, at the end of each run.

```jsonc
{
  "schema_version": 1,
  "last_run_at": "2026-05-20T08:00:00Z",
  "run_count": 3,
  "issues": {
    "PROD-4487": {
      "last_seen_fingerprint": "sha1(opened_at + body + comment count)",
      "type": "incident",            // incident | feature_request | question
      "severity": "P1",              // P0..P3 | null
      "status": "triaged",           // new | triaged | escalated | awaiting_human | resolved
      "parent": "PROD-4521",         // grouped root issue, or null
      "root_cause": "Flag guest-checkout enabled for cohort B (tenant-config v3.2.1)",
      "evidence": ["deploys/recent.json: tenant-config-service v3.2.1 @ 07:12Z"],
      "rejected_hypotheses": ["frontend v12.4.1 (copy change, unrelated)"],
      "confidence": "high",          // high | medium | low
      "runbook": "runbooks/payment-service-degraded.md",
      "analysis_version": 1,         // bump when the analysis changes; allows a new alert
      "last_action": { "kind": "report+slack", "at": "2026-05-20T08:00:00Z", "ref": "reports/2026-05-20T0800Z.md" }
    }
  },
  "run_log": [                       // keep the last 20
    { "run_id": "2026-05-20T08:00:00Z", "outcome": "acted", "issues_processed": ["PROD-4487"], "actions": ["report", "slack x1"], "notes": "" }
  ]
}
```

Act on an issue only if it is absent, its fingerprint changed, or its `analysis_version` must be bumped. No secrets in state.
