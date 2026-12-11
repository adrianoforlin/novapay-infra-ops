# CLAUDE.md - novapay-infra-ops
Agent memory for this repo. Read `POLICY.md` first, every time; it wins over this page.

## The project
- NovaPay: a fictional payments company (AI Agents Bootcamp, The Cloud Bootcamp) for small merchants like
  Bean & Bloom Coffee. The AWS account is real, so the rules are real.
- Serverless app: Lambda `novapay-api`, its CloudWatch logs and alarms.
- Legacy payouts server `novapay-payouts-legacy`: pays the merchants every evening at 18:00. Nobody documented it.

## Who it is for
- NovaPay Infra & Operations team; manager Priya Raman (Head of Infra & Operations).
- Approvals: Priya (legacy server, alarms, logs, on-call) / Luis Ortega (infra code) / Mei Chen (anything touching
  money) / Sam Okafor (security, access, public) / Rachel Kim (monthly cost) / Dana Brooks (architecture).
- Agents in `.claude/agents/`: infra-engineer, security-reviewer, network-engineer, oncall-engineer.

## Rules
- Only NovaPay resources (`novapay-*` or tag `project=novapay`), only `us-east-1`. Not sure? It is not ours: ask.
- Never change the `novapay` stack, `novapay-platform` Lambda, IAM, `NovaPayAgent`/`NovaPayBoundary`, billing.
- Tag what you create: `project=novapay` + `managed-by=hand`.
- Legacy server: only through SSM (`ssm-inventory` skill), never SSH. Wake it with `novapay legacy start`.
- Never print a secret. Say "this file contains a password" and tell the human where it is.
- Money is always integer cents (`1059` = $10.59), never floats.
- `novapay reset`, `destroy`, `handover`: the human types them. Never work around the guard hook.
- "Access denied" on everything: stop and tell the human.

## How we work
- List (read-only) -> Explain in plain words -> Propose (change, proof, undo) -> Wait for OK -> Do, one step at a
  time -> Verify with evidence -> Write it down.
- Explain every command in one plain sentence. Reading is always fine; changing needs an OK.
- Notes go in `ops/` (`INVENTORY.md`, `RUNBOOK.md`); recipes in `.claude/skills/`; on-call agent in `aws-agents/`.

## What done means
- Verified, with evidence next to each finding: the command and the output lines (secrets removed).
- Written in `ops/`, the matching `/status` page row explained, this file kept up to date.
- Committed to the repo with a clear message.

## Current state
- Module 1: mapping in progress. Nothing changed in AWS yet.
