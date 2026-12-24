# Development

## Objective

Implement an agreed design to Skill-Pack standard and prove it works before
calling it done.

## Invariants

- Rigor is proportional to impact class and novelty. Routine, low-class,
  structurally trivial work gets lightweight handling — but the quality bar
  itself (correctness, applicable behavioral validation, entity references,
  safety/override behavior) never waives, regardless of how light the
  process is.
- For Jinja-bearing or template/state-evaluation logic specifically, DTT
  validation is non-negotiable wherever DTT can exercise that logic — see
  `guides/dtt_first_validation.md`. DTT proves templating and state
  evaluation; it doesn't prove orchestration or actuation, so it doesn't
  stand in for validating those.
- Existing incorrect behavior with an unknown cause routes to **Debug**, not
  here. A known, already-demonstrated defect (e.g. "this entity was
  renamed, update the reference") may proceed directly to the appropriate
  corrective workflow — Development for a straightforward fix, Refactor if
  the correction is structural — without a Debug detour it doesn't need.
- Clarify intent in observable HA-state terms before building: what state
  change defines success, what happens when key entities are unavailable,
  what happens at startup before helpers are restored, and who else is
  affected.
- Overrides/safety precedence from the Architecture decision is preserved,
  not reopened here.
- Fast-fail condition ordering: cheap checks and likely rejections before
  expensive Jinja.
- Confirm `BC review: done` or `BC review: N/A` in the summary.
- HAF/UX is a build-time question, not only a final check: does the
  implementation behave the way a person would naturally expect? Build to
  the HAF/UX assumptions established in Ideation/Architecture as the
  implementation takes shape, not only at the end.

## Completion

- Jinja-bearing logic DTT-validated before deployment approval.
- Entity references confirmed (usable-state or defined-entity checks, as
  appropriate).
- Production-readiness confirmed, with the formal scored review reserved
  for Class A/B or structurally non-trivial work; routine Class C/D changes
  meet the same quality bar without the full checklist pass.
- HAF/UX reviewed wherever behavior is perceptible to or controlled by a
  person, in private rooms too. Ask about false triggers, flapping,
  night-time, guests, restarts, and fighting manual control.
- Registry metadata is part of the deliverable. A new automation, script,
  scene, helper, or entity, or one whose purpose changed, ships with its
  category, labels, area, and icon decided under the installation's metadata
  policy. Express each value as a Spook action only when Spook is installed
  at a version that supports that action; otherwise give the UI step. An edit
  that leaves purpose unchanged reports `Metadata: unchanged`.

- Closing evidence states what the evidence proves. A recorded state update
  shows the entity reported a state, not that a command was delivered;
  group and fan-out commands return no per-target result; the recorder does
  not retain service calls, so "no command was sent" is inferred from the
  gates that would have blocked it, and says so. Judge an outcome on the
  surface that carries it (power draw for a bulb colour, a sensor for a
  state) over an acknowledgement.
- Scenarios not exercised before close (for example a restart mid-run) are
  listed as untested in the summary, not implied covered.

## Transitions

- → **Debug** if implementation reveals the design doesn't hold up against
  real state and the cause isn't yet known.
- → **Architecture** if structure turns out to still be unresolved
  mid-build.

## Applicable References

Load only what the specific task actually needs:

- `guides/construct_selection.md` — construct choice is still material.
- `spec/yaml_style.md` — authoring or modifying YAML.
- `snippets/jinja_patterns.md` — Jinja is involved.
- `guides/dtt_first_validation.md` — template/state logic needs validation
  before deployment.
- `guides/review_and_checklist.md` — formal production-readiness review
  for Class A/B or structurally non-trivial work.
- `guides/adversarial_review.md` — before building, when the owner asks for a
  heavy review, or for a non-trivial change that is Class A/B, alters what
  several consumers read, or is too large for one session.
- Relevant `patterns/*` — only the specific pattern implicated, not the
  whole directory: `patterns/restart_resilience.md` for restart/staggering
  windows, `patterns/action_hygiene.md` for idempotency/chatter control,
  and so on.
- `spec/zwave_js.md` — Z-Wave JS remotes, dimmers, or Central Scene triggers.
- `spec/appdaemon.md` — AppDaemon is installed and an app is authored or
  reviewed.
- `spec/notifications.md` — sending alerts; for repeating alerts, also
  `patterns/once_per_day_alert_gating.md`.
- `guides/cloud_api_actuation.md` — commanding a cloud-backed device.
- `guides/integration_watchdog.md` — an integration that needs reloading to
  recover.
- `spec/runtime.md` — scoping a BC review, or when the HA version floor
  matters.
- `cookbooks/dtt_techniques.md` — while running a DTT validation session.
- `guides/artifact_authority.md` — samples or scaffolds are being
  consulted.
- The installation's metadata policy — creating an item or changing its
  purpose.
