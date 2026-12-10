# Runtime & Versioning Policy

- **HA Core floor**: target the latest release **minus ~1 month** (e.g., if latest is 2026.2, support ≥2026.1). Avoid features newer than the floor without explicitly confirming the running HA version.

- **Python**: use the version bundled with HA Core; avoid pinning external interpreters.

- **Add-ons**: AppDaemon, MQTT, and Python Scripts allowed when isolated. Any required integrations must be documented in YAML comments.

- **Restart behavior**: expect graceful restarts. Gate all non-trivial work (anything that makes decisions, allocates resources, or triggers actions) on `timer.ha_startup_delay → idle` with trigger-level `for:`.

- **Validation**: PR should state "Verified on HA <version> (≥ floor)" in the YAML description or adjacent comments.

## Refactor & Upgrade Policy

Any refactor or enhancement includes a backward-incompatible (BC) review scoped to the **artifacts being authored, modified, or reviewed**. Covering releases from the **last 12 months up to and including the current release**, check the breaking-changes entries only for the integrations, services, triggers, and schema the artifact actually uses, and adapt the code for any schema, attribute, service, or behavior change that affects it. Where a monthly release review has already covered a release, reuse its findings for that release. When the artifact relies only on stable core constructs with no recent breaking changes, `BC review: N/A` is the correct outcome.

The **reviewer or developer** must confirm the outcome in their **summary** (not in automation/script artifacts or changelogs) as:
- `BC review: done`
- `BC review: N/A`

> ⚠️ Never copy syntax, examples, or patterns from external sources without first confirming they are valid against the current HA Core version. Model training data lags — official HA documentation is the authoritative source.

Community sources (Reddit, HA forums, blogs) may inform troubleshooting, known issues, and integration-specific gotchas, but are not authoritative for HA syntax, schema, or supported usage — confirm against official documentation before relying on them.

## Attribute Size Limit (16,384 Bytes)

HA's recorder omits the attributes of a state from its history if their
serialized JSON exceeds 16,384 bytes. The live entity keeps its
attributes and they are restored after a restart (restore state has no
such limit), so the entity looks healthy; the loss is in recorded
history, which a History panel cannot reveal. The recorder logs a
warning when it happens.

**Risk pattern**: trigger-based template sensors that accumulate state
via dict-merge (`dict(current, **new)`).

**Guard before committing** (keeps the history complete and bounds growth):
```jinja
{% set proposed = dict(current, **new) %}
{{ current if proposed | tojson | length > 16384 else proposed }}
```

Pair with a `logbook.log` or `persistent_notification` in the action
block so the caller knows the write was rejected.

- The 16,384-byte limit applies to the **total serialized JSON of all
  attributes** on the entity, not just one key.
- State value has a separate 255-character limit.
- `remove_variable` / `clear_variables` branches always reduce size —
  no guard needed on those paths.
