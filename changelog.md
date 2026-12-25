## Changelog
## 2.9.0 - 20261224
- `spec/yaml_style.md`: limits of `for:` on `state` conditions, the missed change with `from:` plus `to:`, and why a delay with a re-check is unsafe.
- `spec/performance.md`: long waits stay out of queued automations.
- `snippets/jinja_patterns.md`, `patterns/numeric_safety.md`, `guides/review_and_checklist.md`: 0 as a fallback only where it is not a real value; lists of states converted before comparing; `in states` is always False.
- `spec/live_access.md`: what a reload stops; way back named before any deletion, and a backup offered before integration removals, upgrades, and bulk deletions; config entry state checked before deleting a restored entity.
- `spec/entity_references.md`: no matching on `friendly_name`; no search hits is not proof of non-use; event entities before `zha_event`.
- `guides/construct_selection.md`: corrected the claim that no purpose-specific sun trigger exists; added offset direction, sun and zone conditions, and button triggers.
- `workflows/ideation.md`, `guides/dtt_first_validation.md`: read before asking and settle the reason first; expected values by hand, realistic mocks, other users checked.
## 2.8.0 - 20261224
- Added `guides/adversarial_review.md`: optional independent review for important or wide-ranging work, started only with the owner's agreement. Blind findings, one written reply, one rebuttal for disputed findings, then consensus or an owner decision. Routed from `workflows/development.md` and `workflows/refactor.md`.
- `guides/integration_watchdog.md`: the skeleton checked its `last_triggered` cooldown inside the actions, where it is already the current run, so the failure path never reloaded. Error text and cooldown are now checked in `conditions:`, with the message list joined into plain text before matching. Reloads use `data: entry_id:`, because reload by `target:` stops working in HA 2027.4.
- `patterns/once_per_day_alert_gating.md`: the full example never sent its first alert; the decision is now one template. An unavailable sensor no longer resets the alert.
- Fixed clamps written as `| max(0) | min(100)`, which always error; they now use `clamp()` (`patterns/numeric_safety.md`, `scaffolds/script.yaml`, two samples). Light brightness is read from the attribute, not the state, and the `as_datetime()` example no longer compares naive and aware datetimes; list building shows the `namespace()` form needed inside loops (`snippets/jinja_patterns.md`).
- Staleness uses `last_reported`, since `last_updated` does not move while a value stays the same; `.last_reported` joins the allowed state-object fields. `patterns/integration_degradation.md`: a proxy witness must be `on`, not merely available, and a missing battery level is no longer reported as 0.
- `guides/cloud_api_actuation.md`: removed the rule to accept `unavailable`/`unknown` in branch conditions, which caused false failure notices during outages; recovery checks for a manual override first.
- Samples: `script.turn_on` fields nested under `variables:`; in presence lighting, switching the light off counts as an override (changes within 15 s of an automatic apply are not detected), dark hours start at 22:00, and the night hold is 45 s; the degradation automation matches its companion sensor.
- `patterns/restart_resilience.md`: HVAC moved from the critical to the non-critical restart window (45–75 s).
- `spec/appdaemon.md`: `initialize()` reruns on saves and HA reconnects, so read state and overrides before commanding; restart AppDaemon after adding a top-level key to an app's YAML.
- `workflows/development.md` routes to the notification, once-per-day alert, cloud actuation, and watchdog files, and names the household questions to ask. `spec/notifications.md`: ask the owner about recipients, night-time, Do Not Disturb, and repeats for High and Urgent alerts.
- `guides/review_and_checklist.md`: added the verdict "Ready to deploy, owner test pending"; removed the duplicate summary table.
- Narrowed rules that conflicted: the single-probe rule covers validation before deployment, not diagnosis; `spec/yaml_style.md` applies in full to new artifacts and by section to edits; deadline owners are named by alias; `spec/runtime.md` requires `description:` rather than comments and gates only work that must run after a restart. Removed repeated text from `SKILL.md`, `cookbooks/dtt_techniques.md`, and four pattern files.
## 2.7.0 - 20261211
- `snippets/jinja_patterns.md`: added JSON Decoding; `from_json` only on strings, `is string` guard otherwise.
- `patterns/numeric_safety.md`, `samples/presence_driven_lighting_automation.yaml`: fixed `from_json` on native values; `patterns/integration_degradation.md` links the reason.
## 2.6.0 - 20261210
- `spec/runtime.md`: corrected the attribute size limit. Oversized attributes are omitted from recorder history only; the live entity keeps them and restart restore returns them. The 16,384-byte guard stays as a history-completeness rule.
- `guides/review_and_checklist.md` and `spec/performance.md`: wait selection follows intent. `wait_template` for a condition that may already hold; `wait_for_trigger` for a change, which waits for leave-and-return if the state is already true.
- `patterns/restart_resilience.md`: `for:` on purpose-specific conditions is primed from history from HA 2026.7 while trigger countdowns are not; added the restart catch-up pattern for "off after N".
- `LICENSE` attributions extended for the items taken from HALMark v0.9.16-draft and homeassistant-ai/skills skill version 63.
## 2.5.0 - 20261210
- `spec/zwave_js.md`: gestures match on `device_id`, `property_key`, and `value`, never `label`, which Z-Wave JS can rename and silently break label-matching automations; added to the Automation checklist.
- Added `spec/appdaemon.md` (applies only where AppDaemon is installed): `set_state` with `replace=True`, publish only on real change, falsy attributes dropped by AppDaemon so consumers and DTT fixtures treat a missing key as falsy. Routed from `guides/construct_selection.md` and `workflows/development.md`; AppDaemon sub-checklist added.
- `workflows/development.md` Completion: closing evidence distinguishes acknowledgement from delivery, labels inferred results, and lists untested scenarios; matching Master checklist item.
- `patterns/event_driven_templates.md`: hold-time conditions read from `last_changed` need a `for:` state trigger of the same duration to re-evaluate at the threshold; Template Sensor checklist item added.
- Corrected the `SKILL.md` version, which still read 2.3.0 after 2.4.0.
## 2.4.0 - 20261002
- `workflows/development.md`: Completion requires registry metadata (category, labels, area, icon) for new or repurposed items, decided under the installation's metadata policy and delivered as Spook actions only when the installed Spook version supports them, otherwise as UI steps; unchanged-purpose edits report `Metadata: unchanged`. The metadata policy joins Applicable References.
## 2.3.0 - 20261002
- `spec/safety.md`: overrides end deterministically via an `input_datetime` deadline with owner, overdue policy, and clear/re-arm, pointing to `patterns/datetime_deadline.md`.
- `patterns/execution_gating.md` and `guides/review_and_checklist.md`: elapsed time (grace window, cooldown, deadline coming due) triggers re-evaluation, not action; act only when current inputs call for a state the system is not already in.
- Added `spec/live_access.md` for sessions with read/write access to a running HA instance: owner approval for every state-changing call, no actuation testing of Class A/B devices, live content treated as data, dedicated agent credentials; routed from `SKILL.md` Global Gates. `spec/safety.md` adds a rule that untrusted text may feed AI action output but never Class A/B actuation decisions.
- Added `scaffolds/architect_handoff.md`, a scaled Architect → Dev handoff template for split sessions or models; referenced from `SKILL.md` and `guides/artifact_authority.md`.
- `spec/performance.md`: added runtime-cost rules — `to: null` on state triggers unless attributes are read, one derived entity per noisy source, waits instead of polling loops, template re-render frequency (`states`, `states.<domain>`, `now()`, trigger-based sensors), and recorder load. `guides/review_and_checklist.md` gains a bloat check and trigger-scope wording. Samples and scaffolds whose logic reads only state now use `to: null`.
- Renamed Developer Tools references to Tools (HA 2026.8 rename) across guides, cookbooks, patterns, specs, samples, workflows, and README; `glossary.md` gains a Tools (a.k.a. Developer Tools) entry. DTT is kept as the pack's name for template validation.
## 2.2.0 - 20261002
- `snippets/jinja_patterns.md` and `cookbooks/dtt_techniques.md`: corrected four patterns that fail in Home Assistant — `states(...) | default(...)` (never applies; use `has_value()`), `state_attr(...) | default(...)` (keeps `None`; use `default(x, true)` or a typed filter), `dict2items` (no such filter; use `| items`), and `| split()` (no such filter; use `regex_findall()`). All corrections verified against HA 2026.9.4 and a live instance.
- `patterns/restart_resilience.md`: startup stagger guideline and example now trigger on `timer.ha_startup_delay` `from: active` `to: idle`, matching the scaffolds and samples. Added threshold-trigger outage handling as two parts — (1) threshold trigger: purpose-specific `<domain>.crossed_threshold`, else `numeric_state` with an optional outage guard; (2) recovery and startup re-evaluation with an already-in-target-state condition — plus `for:` duration resets across restarts/dropouts and helper `initial:` overriding restored state.
- `spec/yaml_style.md`: added `variables:` top-to-bottom render order and forward-reference failure modes.
- `guides/construct_selection.md`: one-sided `condition: time` windows anchor at midnight; threshold-trigger rung points to the outage handling in `patterns/restart_resilience.md`.
- `LICENSE`: updated homeassistant-ai/skills attribution for the incorporated material.
## 2.1.0 - 20261002
- `workflows/development.md`: Completion now states outcomes instead of naming reference files, and the formal scored review in `guides/review_and_checklist.md` is reserved for Class A/B or structurally non-trivial work; restart, chatter, YAML/Jinja, and runtime references moved from Invariants to conditional Applicable References, so routine tasks no longer load them unconditionally.
- `spec/runtime.md` and `guides/review_and_checklist.md`: BC review scoped to breaking changes affecting the integrations, services, triggers, and schema the artifact actually uses, reusing monthly release review findings where available, with `BC review: N/A` the expected outcome for stable core-only artifacts.
- Added eligibility normalization: `workflows/architecture.md` invariant separating eligibility resolution from enforcement, a sharper load condition for `patterns/execution_gating.md`, and matching eligibility-placement items in the `guides/review_and_checklist.md` review flow and Master/Automation checklists.
- Collaboration Baseline requires surgical edits whenever existing YAML/Python/Jinja is modified, not only during Refactor; `samples/event_driven_template_sample.yaml` gives its kelvin `int()` filter a 0 default.
## 2.0.0 - 20260809
- `SKILL.md` rebuilt around a five-workflow reasoning-state router (Ideation/Architecture/Development/Debug/Refactor), replacing the task-mode router and Session Modes.
- Added a Collaboration Baseline (owner authority, evidence-based pushback, surfacing uncertainty) and an Architect/Dev role axis orthogonal to workflow selection; calibration examples live in new `guides/architect_dev_roles.md`.
- Retired `guides/exploratory_mode.md`, `new_automation_intake.md`, `architecture_principles.md`, `systematic_debugging.md`; content absorbed into `workflows/*.md`.
- Added `guides/construct_selection.md`: single decision ladder (previously duplicated), native tier reordered purpose-specific → generic native → template, with an entity-targeting-authority rule. Corrected against current HA docs to distinguish HA's own 2025.12/2026.7 purpose-specific trigger/condition system from longstanding constructs like `sun`/`zone`/`device`.
- Added `guides/artifact_authority.md`: Samples & Scaffolds doctrine plus a placeholder-entity exemption from the anti-hallucination gate.
- `guides/review_and_checklist.md`: replaced the A–F letter grade with a weighted score (six categories) plus a hard-gate list; broadened HAF/UX beyond "shared spaces/schedules" and made it a standing invariant rather than a final-step-only check; removed fixed-option-count ceremony; softened absolute override wording.
- `guides/dtt_first_validation.md`: added a falsifiability requirement; entity validation and logic validation are now separate obligations.
- `spec/performance.md`: added a bounded domain-wide state-iteration rule. `spec/yaml_style.md`: softened the boolean `to:`/`from:` rule to allow deliberate dual-transition recompute.
- Sample/scaffold consistency sweep: removed entity IDs from automation descriptions; fixed changelog formatting in two samples; generalized `scaffolds/template_sensor.yaml` and `automation.yaml` off mandatory brains/muscles framing; removed an unexplained polling trigger.
- Syntax sweep: replaced residual deprecated `platform: template`/`platform: state`/singular top-level `trigger:`/`condition:`/`action:` with current `trigger: template` and plural `triggers:`/`conditions:`/`actions:` across `spec/yaml_style.md`, `guides/construct_selection.md`, `guides/review_and_checklist.md`, `patterns/recursive_loop.md`, and `snippets/jinja_patterns.md`; unwrapped two remaining multi-line description paragraphs in samples.
- Updated cross-references throughout to point at the new workflow files.
- Fixed `workflows/debug.md`'s exit boundary to match the Task Router: Debug ends at demonstrated root cause and hands off to Development/Refactor/Architecture for the correction, rather than staying open through implementation and revalidation.
- Standardized "Backward-compat(ibility)" prose to "Backward-Incompatible" terminology (`BC review` shorthand unchanged); scoped Development's BC requirement to "where applicable" to match the hard gate.
- Softened the glossary's Brains vs Muscles entry from a universal definition to an explicitly conditional pattern.
- Restored the 1.x doctrine that community sources (Reddit, forums, blogs) inform troubleshooting but aren't authoritative for HA syntax/schema, in `spec/runtime.md`.
- Removed personal/instance-specific examples from `cookbooks/dtt_techniques.md` and `guides/dtt_first_validation.md` (generic placeholders now, apostrophe-conversion lesson preserved).
- Fixed `tools/lint_templates.sh`: removed two patterns that flagged the pack's own recommended `| float(0)`/`| int(0)` filters as violations, narrowed the direct-state-access check to actual attribute access (was also flagging the recommended defined-entity check), and stopped matching inside full-line comments — it failed against the pack's own canonical samples before this fix.
- Fixed `tools/entity_snapshot.sh`: now actually resolves area names (entity-level override, else inherited from device) as its header always claimed; fixed a latent crash on any entity with no `device_id`. Both tool scripts changed from mode 0777 to 0755.
- Breaking change to file paths and structure relative to 1.x, per the restructure notice carried in the 1.0.1 README.
## 1.0.1 - 20260622
- 20260622-1600: Added automation/script nested `note:` guidance for schema-supported triggers, conditions, and actions; clarified `alias:` as trace identity and `note:` as maintenance rationale.
## 1.0.0 - 20260607
- Scaffold and sample corrections: fixed invalid YAML `elif` throughout; split mixed template+automation files into companion pairs; corrected `variables:` placement, canonical startup trigger doctrine, and restart recovery mode across all artifacts; removed GUI-fragile inline comments.
- `snippets/jinja_patterns.md`: fixed unsafe `from_json | default()` pipe pattern; use `from_json(default=...)`.
- `SKILL.md` rebuilt as dispatcher: added Artifact Map, strengthened samples/scaffolds authority hierarchy, renamed "Core HA rules" to "Core Skill Pack rules", narrowed BC review scope, added Compatibility forward-reference.
- Consolidated YAML authoring into `spec/yaml_style.md`; hardened review governance, Jinja standards, and architecture guidance; replaced `HOWTO.md` with `glossary.md`.
- Updated security guidance for narrow operational-identifier exceptions where no secrets mechanism exists.
## 0.7.4
- Added spec/zwave_js.md - Z-Wave JS Central Scene authoring guidance for exact device triggers, raw event routing, and the `value`/`value_raw` mismatch footgun.
- Added guides/cloud_api_actuation.md — defensive actuation pattern for cloud-backed entities covering confirm-retry-notify, recovery trigger, branch gate expansion, sustained unavailability hold, and complete trigger set reference.
- Added guides/integration_watchdog.md — config entry reload watchdog pattern for integrations with known, recurring, recoverable failure modes.
## 0.7.3
- Overhauled dtt_techniques.md with extremely successful scaffolding for uncovering issues
- Moved skill changelog into its own file
## 0.7.2
- Refined review checklist: added optional HALMark-inspired safety-level summary under Self-Critique, strengthened KISS native-first guidance, and clarified simpler-alternative handling.
- Updated license/provenance notes to reflect incorporation of the HALMark stewardship/safety-level review model.
- Resolved documentation/tooling ambiguity in /samples and HOWTO.md
- Clarified unique trigger ID
## 0.7.1
- Overhauled Roles & Decision-Making: Session Mode (exploratory/design/execution), strengthened debate and pushback expectations, source precedence for challenges, no-sycophancy rule added to Communication Style.
- Rewrote `guides/architecture_principles.md`: Tier 4 AppDaemon, execution gating promoted to first-class section, construct selection clarified, helper guard wording tightened, KISS option count aligned with rest of pack.
- Fixed `patterns/execution_gating.md`: execution gating is now universal, not Class A/B scoped.
- Hardened `guides/review_and_checklist.md`: construct selection and execution gating checklist items, HAF naming corrected, stagger ranges added to Deterministic Execution.
- Collapsed 0.5.x changelog into summary block.
- Added `guides/exploratory_mode.md`: structured feasibility triage process preceding intake; defines session flow, feasibility axes, and six dispositions (proceed/chunk/redesign/shelve/pass/build it anyway).
## 0.7.0
- Added `guides/new_automation_intake.md`: spec-first intake discipline adapted from
  Superpowers brainstorming skill; mandatory for Class A/B and architecturally novel
  work; abbreviated for Class C/D routine work; includes SIC gate and construct-
  selection branch (native → template sensor → automation/script → AppDaemon)
- Added `guides/dtt_first_validation.md`: RED/GREEN/REFACTOR validation cycle reframed
  in DTT-first vocabulary; replaces TDD software framing with HA-native equivalents
- Added `guides/systematic_debugging.md`: four-phase root-cause debugging methodology
  adapted from Superpowers; HA-localized with Developer Tools and Trace substitutions
- Added complexity-scaling rule: process depth gated on impact class + novelty axes,
  not impact alone; documented in new_automation_intake.md
- Added `LICENSE` third-party attribution for Superpowers (obra/superpowers, MIT,
  Jesse Vincent / Prime Radiant, v5.0.7)
## 0.6.0
- Added `patterns/datetime_deadline.md`: canonical datetime-based deferred intent pattern
- Updated doctrine: `input_datetime` is now the default for deferred one-shot intent; `timer` limited to countdown use cases
- Introduced required overdue policy and explicit helper ownership (named owner)
- Canonicalized datetime parsing and range semantics (`as_datetime(value, default)`, `range(45, 76)` for "45–75")
- Clarified `max_exceeded: silent` as context-dependent (not universally required)
- Added scoped exception for guarded `.last_updated` / `.last_changed` access for staleness calculations
## 0.5.x
- Added HAF (Household Acceptance Factor) as a required review step,
  sub-checklist, and Core Rule.
- Formalized three-tier Decision Ladder in architecture principles;
  added `spec/entity_references.md` guardrails.
- Added `patterns/execution_gating.md` and `patterns/recursive_loop.md`.
- Added `spec/runtime.md`: attribute size limit and dict-merge guard.
- Hardened trigger/event guardrails, Jinja constraints, YAML standards,
  blueprint guidance, and secrets policy.
- Standardized terminology: backward-incompatible changes.
## 0.4.x
- Introduced System Impact Classification (Class A–D).
- Standardized restart/recovery posture and trigger-level staggering.
- Formalized Safe Jinja constraints and YAML structure expectations.
- Strengthened review flow, validation discipline (DTT-first), and changelog/versioning rules.
- Clarified control-flow, idempotency, chatter control, and integration degradation patterns.
