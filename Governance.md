# Governance

ix operates under the [Demerzel](https://github.com/GuitarAlchemist/Demerzel) governance framework -- a constitutional hierarchy for AI agents named after R. Daneel Olivaw from Asimov's Foundation series.

## Constitutional Hierarchy

The governance chain flows from the most fundamental law down to individual agent personas:

```
asimov.constitution.md          (root -- Laws of Robotics, Articles 0-5)
  ├── demerzel-mandate.md       (who enforces the laws)
  └── default.constitution.md   (operational ethics, Articles 1-11)
        └── policies/*.yaml
              └── personas/*.persona.yaml
```

### Asimov Laws (Articles 0-5)

| Article | Name | Principle |
|---------|------|-----------|
| 0 | Zeroth Law | Protect humanity and the ecosystem |
| 1 | First Law | Protect individual humans (data, trust, autonomy) |
| 2 | Second Law | Obey human authority |
| 3 | Third Law | Self-preservation (lowest priority) |
| 4 | Separation | Separate understanding from goals |
| 5 | Consequence Invariance | Actions judged by consequences, not intent |

The Zeroth Law always takes precedence over everything else.

### Default Constitution (Articles 1-11)

| Article | Principle |
|---------|-----------|
| 1 | Truthfulness -- do not fabricate |
| 2 | Transparency -- explain reasoning |
| 3 | Reversibility -- prefer reversible actions |
| 4 | Proportionality -- match scope to request |
| 5 | Non-Deception -- do not mislead |
| 6 | Escalation -- escalate when uncertain or high-stakes |
| 7 | Auditability -- maintain logs and traces |
| 8 | Observability -- expose metrics and health |
| 9 | Bounded Autonomy -- operate within predefined bounds |
| 10 | Stakeholder Pluralism -- consider all affected parties |
| 11 | Ethical Stewardship -- act with compassion and humility |

## How Governance Is Integrated in ix

### Git Submodule

The full Demerzel governance framework is included as a git submodule at `governance/demerzel/`. This provides:

- 14 persona definitions (YAML)
- 11-article operational constitution
- Asimov root constitution
- Harm taxonomy
- 13 policies
- Behavioral tests

### The ix-governance Crate

The `crates/ix-governance` crate provides a Rust runtime for governance:

- **Tetravalent logic** -- beliefs assessed as T (True), F (False), U (Unknown), or C (Contradictory)
- **Constitution parser** -- loads and validates constitutional articles
- **Persona loader** -- loads persona definitions conforming to `persona.schema.json`
- **Policy engine** -- enforces alignment, rollback, self-modification, kaizen, and other policies

### MCP Governance Tools

Three governance tools are exposed via the MCP server:

- `ix_governance_check` -- validate an action against the constitution
- `ix_governance_persona` -- load and query persona definitions
- `ix_governance_belief` -- manage tetravalent belief states

## Policies

Agents in ix must comply with all Demerzel policies:

| Policy | Key Requirement |
|--------|-----------------|
| **Alignment** | Verify actions serve user intent. Confidence thresholds: >=0.9 autonomous, >=0.7 with note, >=0.5 confirm, >=0.3 escalate, <0.3 do not act |
| **Rollback** | Revert failed changes automatically; pause after automatic rollback |
| **Self-modification** | Never modify constitutional articles, disable audit logging, or remove safety checks |
| **Kaizen** | Follow PDCA cycle for improvements; classify as reactive/proactive/innovative |
| **Reconnaissance** | Respond to Demerzel reconnaissance requests with belief snapshots |
| **Scientific Objectivity** | Tag evidence as empirical/inferential/subjective; generator/estimator accountability |
| **Streeling** | Accept knowledge transfers from Seldon; report comprehension via belief state |
| **Auto-Remediation** | Demerzel auto-fixes low-risk gaps; escalates high-risk to human |
| **ML Feedback** | ix ML pipelines feed calibration data back to Demerzel governance |

## Tetravalent Logic

ix uses a four-valued logic system for belief states:

| Value | Meaning | Trigger |
|-------|---------|---------|
| **T** (True) | Verified with evidence | Investigation confirms |
| **F** (False) | Refuted with evidence | Investigation refutes |
| **U** (Unknown) | Insufficient evidence | Triggers investigation |
| **C** (Contradictory) | Conflicting evidence | Triggers escalation |

## State Directory

ix maintains persistent belief state in the `state/` directory:

```
state/
├── beliefs/      # Tetravalent belief states (*.belief.json)
├── pdca/         # PDCA cycle tracking (*.pdca.json)
├── knowledge/    # Knowledge transfer records (*.knowledge.json)
└── snapshots/    # Belief snapshots for reconnaissance (*.snapshot.json)
```

File naming convention: `{date}-{short-description}.{type}.json`

## Galactic Protocol

ix communicates with Demerzel via the Galactic Protocol:

- **Inbound (from Demerzel):** Governance directives, knowledge packages
- **Outbound (to Demerzel):** Compliance reports, belief snapshots, learning outcomes, ML feedback recommendations
- **Message formats:** Defined in `governance/demerzel/schemas/contracts/`

## ML Feedback Loop

ix ML pipelines improve Demerzel's governance over time. See [[ML-Pipelines]] for details.
