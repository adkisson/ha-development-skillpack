# AppDaemon Runtime Behavior

Applies only when AppDaemon is installed and the task authors or reviews an AppDaemon app. Sessions without AppDaemon skip this file.

## Reloads and restarts

- `initialize()` reruns when the app or its settings are saved and when HA reconnects; read current state and overrides before sending any command.
- After adding a top-level key to an app's YAML, restart AppDaemon. Its reload can raise `KeyError` on the new key and leave the app running new code with the old arguments.

## Publishing state with `set_state`

- Call `set_state(entity_id, state=..., attributes=..., replace=True)` when the app owns the entity's full attribute set. Without `replace=True`, AppDaemon merges the new attributes into whatever the entity already holds, so stale and unintended attributes accumulate, and each call can write a new recorder row even when nothing meaningful changed.
- Publish only on a real change of state or attributes, not on every app cycle.

## Falsy attributes are dropped

AppDaemon can drop attributes whose value is `False`, `0`, or `None` when it publishes state, including inside nested dicts and lists. The entity then lacks the key entirely rather than carrying a falsy value.

- Templates and automations reading an AppDaemon-published attribute treat a missing key as falsy: use `state_attr(...) | default(false, true)` or a typed filter such as `| int(0)`, and never test `is defined` to mean "true".
- When the distinction matters, publish a non-falsy representation instead: a string (`'yes'`/`'no'`), an enum, or `1`/`2`.
- DTT and test fixtures must model the dropped key, not a present `false`/`0`, so the validation exercises what the entity really looks like.
