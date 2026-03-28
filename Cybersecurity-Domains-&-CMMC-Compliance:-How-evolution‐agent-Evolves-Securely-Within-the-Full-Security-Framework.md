# Cybersecurity Domains & CMMC Compliance: How evolution-agent Evolves Securely Within the Full Security Framework

> Last updated: March 2026 | Maintained by AGI Corporation

This guide maps `evolution-agent`'s autonomous epoch lifecycle to every major **Cybersecurity Domain** from the AGI Corp framework, documents which **CMMC Level 2 controls** each epoch phase satisfies, and explains how BMFA and CUI encryption requirements are enforced at every stage of agent self-modification.

---

## Cybersecurity Domains Coverage Matrix

| Cybersecurity Domain | evolution-agent Involvement | Phase of Epoch |
|---|---|---|
| **Security Architecture** | Mutation proposals validated against security architecture constraints | MUTATING, VALIDATING |
| **Risk Assessment** | Pre-epoch fitness evaluation is a formal risk assessment | EVALUATING |
| **Governance** | All epoch events logged with policy version; WSP compliance checked | ALL phases |
| **Framework & Standard** | NIST/CMMC control satisfaction tracked per epoch | COMMITTING |
| **Security Operation** | Epoch anomalies feed SIEM; self-heal triggers SOC workflow | MONITORING |
| **Threat Intelligence** | IOC feeds influence mutation fitness scores | EVALUATING, MUTATING |
| **User Education** | Epoch capability announcements trigger awareness updates | BROADCASTING |
| **Physical Security** | Epoch state stored in physically secured HSM-backed storage | COMMITTING |
| **Identity & Access** | BMFA required for all epoch commit and rollback operations | COMMITTING, ROLLBACK |

---

## CMMC Level 2 Controls Per Epoch Phase

### Phase: EVALUATING (Risk Assessment)

```yaml
cmmc_controls_evaluating:
  RA.2.141: "Periodically assess risk to organizational operations"
    evidence: "Fitness scorecard generated; risk factors quantified per control domain"
  RA.2.142: "Scan for vulnerabilities in organizational systems periodically"
    evidence: "Pre-epoch vulnerability scan of current agent state via integration with Tenable/Qualys"
  SI.2.214: "Identify and correct information system flaws"
    evidence: "Fitness evaluator identifies degraded capabilities as flaws requiring remediation"
```

### Phase: MUTATING + SANDBOXING

```yaml
cmmc_controls_mutation:
  CM.2.061: "Establish and maintain baseline configurations"
    evidence: "Baseline agent state snapshotted before any mutation begins"
  CM.2.062: "Establish and maintain a policy and procedure for managing configuration changes"
    evidence: "Mutation proposals go through guardrails- approval workflow before sandbox execution"
  CM.3.068: "Restrict, prioritize, and document configuration changes"
    evidence: "All mutations classified by risk tier; high-risk mutations require human approval"
```

### Phase: VALIDATING (guardrails- Review)

```yaml
cmmc_controls_validation:
  IA.3.083: "Use multifactor authentication for network access"
    evidence: "BMFA required for guardrails- to issue validation certificate"
  IA.3.084: "Employ replay-resistant authentication mechanisms"
    evidence: "BMFA blockchain signature unique per validation session"
  AC.3.021: "Authorize remote execution of privileged commands"
    evidence: "guardrails- policy verdict required before any privileged mutation commits"
```

### Phase: COMMITTING

```yaml
cmmc_controls_commit:
  AU.2.041: "Ensure that the actions of individual users can be traced"
    evidence: "BMFA blockchain entry created per commit; cryptographically linked to epoch version"
  AU.2.042: "Create and retain system audit logs to the extent needed"
    evidence: "Epoch commit logs retained 365 days minimum in immutable storage"
  CM.2.061: "Maintain baseline configurations"
    evidence: "New baseline established post-commit; prior baseline archived with SHA-256 hash"
  SC.3.177: "Employ FIPS-validated cryptography when protecting the confidentiality of CUI"
    evidence: "All CUI in epoch metadata encrypted with AES-256-GCM (FIPS 140-3)"
```

### Phase: BROADCASTING (NANDA)

```yaml
cmmc_controls_broadcast:
  AC.2.006: "Limit use of portable storage devices on external systems"
    evidence: "NANDA broadcasts do not include raw CUI; capability manifests are sanitized"
  SI.1.210: "Identify, report, and correct information system flaws"
    evidence: "Capability updates broadcast to downstream agents for synchronized patching"
```

---

## BMFA Integration in the Epoch Lifecycle

Blockchain Multi-Factor Authentication (BMFA) is enforced at three critical epoch gates:

```python
from evolution_agent.security import BMFAGate

bmfa = BMFAGate(
    blockchain_provider="internal_dlt",
    fips_validated=True,
    required_factors=3  # Token + blockchain sig + behavioral
)

# Gate 1: Before sandbox execution begins
@epoch.before("SANDBOXING")
def gate_sandbox_entry(epoch_context):
    bmfa.verify(actor=epoch_context.triggering_agent, action="start_sandbox")

# Gate 2: Before guardrails- validation submission
@epoch.before("VALIDATING")
def gate_validation(epoch_context):
    bmfa.verify(actor=epoch_context.triggering_agent, action="submit_for_validation")

# Gate 3: Before commit to main branch
@epoch.before("COMMITTING")
def gate_commit(epoch_context):
    bmfa.verify(actor=epoch_context.triggering_agent, action="commit_epoch")
    # BMFA creates immutable blockchain entry as CMMC AU evidence
    ledger.record(epoch_version=epoch_context.version, actor=epoch_context.triggering_agent)
```

---

## CUI Protection in Epoch Artifacts

Epoch artifacts may contain CUI-classified content — capability descriptions, mutation logs, fitness scores — all requiring NIST SP 800-171 §3.13 cryptographic protection:

```yaml
epoch_cui_protection:
  artifact_types:
    capability_manifest:
      sensitivity: CUI_DEFENSE_CRITICAL
      encryption: AES-256-GCM
      key_storage: HSM
      access_control: BMFA_REQUIRED
      
    mutation_log:
      sensitivity: CUI_SPECIFIED
      encryption: AES-256-GCM
      key_storage: HSM
      retention_days: 365
      
    fitness_scorecard:
      sensitivity: CUI_SPECIFIED
      encryption: AES-256-CBC + HMAC-SHA256
      key_storage: AWS_KMS
      
    nanda_broadcast_payload:
      sensitivity: PUBLIC  # Sanitized before broadcast
      cui_fields_excluded: true
      sanitization_verified_by: guardrails
```

---

## Vulnerability Management Integration

Aligned with the **Security Operation** and **Risk Assessment** cybersecurity domains:

```python
from evolution_agent.security import VulnerabilityIntegration

vuln = VulnerabilityIntegration(
    scanners=["Tenable", "Qualys"],
    schedule="pre_epoch_trigger",  # Scan before each epoch starts
    findings_threshold={
        "CRITICAL": 0,      # Zero tolerance: block epoch if any CRITICAL
        "HIGH": 0,          # Block epoch if unpatched HIGH findings
        "MEDIUM": 5,        # Warn; epoch proceeds with documented risk acceptance
    },
    sapient_x_ingestion=True,   # All findings stored in knowledge graph
    cmmc_evidence_export=True   # Auto-generate RA.2.141/RA.2.142 evidence
)

@epoch.before("TRIGGERED")
def pre_epoch_vuln_scan(epoch_context):
    result = vuln.scan_current_state()
    if result.has_blockers():
        epoch_context.cancel(reason=f"Vulnerability blockers: {result.blockers}")
        guardrails.alert(result)  # Notify guardrails- of blocking findings
```

---

## Threat Intelligence Feed Integration

Aligned with the **Threat Intelligence** cybersecurity domain (External, Internal, Contextual, IOCs, Intel. Sharing):

```yaml
threat_intel_epoch_integration:
  feeds:
    external:
      - MITRE_ATT&CK: agent_relevant_techniques
      - CISA_KEV: known_exploited_vulnerabilities
    internal:
      - guardrails_policy_violations
      - sapient_x_anomaly_detections
    contextual:
      - peer_agent_behavioral_baselines
      - prior_epoch_failure_patterns
      
  fitness_score_adjustments:
    ioc_match_penalty: -20  # Reduce fitness score if IOC match found
    known_vuln_penalty: -35  # Significant penalty for exploitable CVE
    clean_threat_intel_bonus: +5  # Reward clean intelligence posture
```

---

## Framework & Standards Mapping

| Framework | evolution-agent Control Coverage |
|---|---|
| **NIST SP 800-171** | §3.4 CM, §3.5 IA, §3.3 AU, §3.11 RA, §3.13 SC |
| **CMMC Level 2** | CM.2.061-068, IA.3.083-084, AU.2.041-042, RA.2.141-142 |
| **DFARS 252.204-7012** | Epoch commit logs as cyber incident audit evidence |
| **FedRAMP Moderate** | CM-3, IA-2(1), AU-2, RA-5, SC-28 |
| **NIST** (Framework & Standard domain) | CSF Identify, Protect, Detect, Respond, Recover |
| **ISO/IEC 27001** | A.12.1 (Operations), A.12.6 (Vulnerability Management) |

---

## Related Wiki Pages

- [Evolution-Agent: Epoch Lifecycle Guide](https://github.com/AGI-Corporation/evolution-agent/wiki/Evolution%E2%80%90Agent:-Epoch-Lifecycle-&-Cross%E2%80%90Repo-Integration-Guide)
- [Guardrails: BMFA & CUI Compliance Guide](https://github.com/AGI-Corporation/guardrails-/wiki/BMFA,-CUI-Encryption-&-Cybersecurity-Domains:-guardrails%E2%80%90-Compliance-Integration-Guide)
- [Sapient.x: CMMC & 802.1X Guide](https://github.com/AGI-Corporation/Sapient.x/wiki/CMMC-Controls,-IEEE-802.1X-&-CUI-Data-Protection:-Sapient.x-Compliance-Knowledge-Graph-Guide)

## Related Discussions

- [Self-Healing Agent Architecture](https://github.com/AGI-Corporation/evolution-agent/discussions/16)
- [Epoch Lifecycle Management](https://github.com/AGI-Corporation/evolution-agent/discussions)
