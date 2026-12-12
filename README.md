# AppSec Decision Intelligence

> **Author:** Dr. Devjyoti Raha
A deterministic, evidence-first decision platform for application-security findings.

## Why this exists

Enterprise AppSec programs produce more alerts than analysts can reliably triage by hand. This project turns scanner evidence, policy, asset context, and approved exception data into explainable decisions. It is designed as a practical extension of research into GNN-assisted review of security-alert dismissals.

## Core principle

**An LLM may assist analysis, but it never makes the final enforcement decision.** Final outcomes are produced by versioned policy rules, schema validation, evidence requirements, and deterministic scoring.

## Target capabilities

- Normalize findings from SAST, SCA, secrets, DAST, API-security, and cloud-security sources.
- Enrich findings with repository, service, business-criticality, exploitability, and remediation evidence.
- Apply policy-as-code gates and produce an auditable allow, block, escalate, or exception-required result.
- Use ML/GenAI only for bounded tasks such as evidence summarization, classification support, and analyst guidance.
- Emit signed decision records that can be replayed against the same inputs.

## Architecture

```text
Security findings -> Normalization -> Evidence enrichment -> Deterministic policy engine
                                               |                    |
                                               v                    v
                                      Bounded AI assistance   Decision record + audit trail
```

## Delivery roadmap

1. Define canonical finding and decision schemas.
2. Implement rule-based prioritization and policy evaluation.
3. Add synthetic fixtures, golden tests, and replayable decision traces.
4. Integrate bounded RAG/LLM assistance behind strict schemas.
5. Connect approved MCP tools and CI/CD policy gates.

## Reproducibility contract

Every run records the policy version, input hash, dependency lockfile, model/prompt version when applicable, configuration, and output hash. Test fixtures contain no production secrets or proprietary findings.

## Status

Repository scaffold. The first implementation milestone is canonical schemas plus a deterministic decision evaluator.
