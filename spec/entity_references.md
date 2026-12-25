# Entity References

## Prefer entity_id over device_id

- **Always use `entity_id`** in triggers, conditions, actions, and service call targets.
- `device_id` is an internal registry identifier that changes silently when a device is removed and re-added (re-pair, coordinator swap, exclusion/inclusion). Automations break with no error — they simply stop executing.
- `entity_id` is stable across re-pairs as long as the entity name is not manually changed in the registry.

## Target selectors

- Use `entity_id` in `target:` blocks. Use `area_id` when the intent is broadcast control across all devices in an area (e.g., turn off all lights in an area).

## Names are for display

- Never find or match entities by `friendly_name`. It can change when an
  entity or its device is renamed or an integration splits a device, and it
  is planned for deprecation (HA 2026.11). Match on `entity_id`, area, or
  label. In message text use `entity_name()`, `device_name()`, and
  `area_name()`.

## ZHA button/remote exception

- Check for an `event.*` entity first: ZHA provides them for most remotes and
  wall switches from HA 2026.12. If there is one, trigger on it
  (`guides/construct_selection.md`) and skip the rest of this section.
- Buttons and remotes that fire events only and have no state entity cannot use state triggers. For these, use a `zha_event` trigger with `device_ieee` (the hardware MAC address).
- Document in the automation `description:` that the trigger relies on a ZHA MAC address and must be updated if the physical device is swapped.

## Proving an entity is unused

- A search with no hits is not proof. Area, device, and label targets,
  helper and integration settings made in the UI, dashboards, AppDaemon
  apps, and external systems can use an entity without its ID appearing in
  automation or script YAML. Check those, or say they were not checked.
