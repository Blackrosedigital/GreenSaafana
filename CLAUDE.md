# GreenSaafana

Settlement services on Hedera, plus APIs and a client portal. GreenSaafana moves money and tokenised assets for institutions, so it follows the playbook's financial-grade rules (key management, four-eyes control, hash-chained audit log, daily ledger reconciliation).

## Engineering playbook

This repo follows the Black Rose Digital engineering playbook (`Blackrosedigital/engineering-playbook`, private).

- **Where it is:** clone it beside this repo as `../engineering-playbook`. If it is not there, read files with `gh api repos/Blackrosedigital/engineering-playbook/contents/<path> --jq .content | base64 -d`. Never copy playbook files into this repo.
- **Read before acting:** `README.md`, the `playbook/` file for the area you are working in, and this product's annex, `annexes/greensaafana.md`.
- **Precedence:** the playbook sets the floor. This file and the annex may be stricter, never looser.
- **Agents:** `.claude/agents/` holds the six shared agents (architect, security, code-review, testing, devops, compliance). They are synced from the playbook; do not edit them here.
- **Three gates, all approved by Christopher:** design (architect, security), merge (code-review, testing, security), release (devops, compliance).
- **Records:** ADRs in `docs/adr/`, threat models in `docs/security/`, compliance checklists in `docs/compliance/`, runbooks in `docs/runbooks/`.

### Commands

- Install: to be added
- Lint: to be added
- Test: to be added
- Coverage: to be added
