---
name: spec-review
description: Use when reviewing cellnode or cellnode-cloud specs, or when recording or resolving review findings.
---

# Spec review

## Who reviews

A fresh agent that has not seen the drafting conversation. Give it only the repo paths and this skill.
It reports findings and changes no spec.

## What to read

All specs in `cellnode/specs` and `cellnode-cloud/specs`, and `docs/PLAN.md` in both repos.

## What to check

1. Contradictions between specs, and with the frozen plans.
2. Requirements that are unclear, cannot be verified, or name no single owner.
3. Missing cases: power loss, no coverage, lost or stolen device, replaced device, lapsed subscription,
   old firmware with new cloud.
4. Security: keys, setup page, updates, API, separation of customers.
5. Claims about chips, protocols, libraries and licenses that need checking. Say what was checked, with the
   source, and what was not.
6. Power and capacity figures: redo the arithmetic.
7. Anything that must not be in the public repo: prices, costs, margins, buyers, secrets, cloud internals.
8. Design or code that has crept into a spec.

## Each finding

Spec and requirement ID, severity, what goes wrong (a concrete case), and a suggested change.
Severity: **High** (unsafe, data or money lost, or cannot be built), **Medium** (wrong behaviour or
rework), **Low** (wording).

## The log

`cellnode-cloud/reviews/log.md` (private), for both repos.

- Read it first. Do not raise a finding again unless the fix failed or there is new evidence.
- IDs are `REV-001` onwards and never reused. Rows are never deleted.
- Status: **Open**, **Fixed** (with commit), **Rejected** (with the reason), **Deferred** (with what it waits
  for).
- Only the owner may reject or defer a High or Medium finding.
- A fix is made in the spec that owns the behaviour, following `spec-refinement`.
- After fixes, a reviewer checks each Fixed row. If the problem remains, it goes back to Open.
