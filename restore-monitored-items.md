fix(client): restore the current settings of monitored items after a reconnect

When the client reconnects and the server has dropped the subscription, `Subscription.recreate()` creates the monitored items again. It uses the settings from when they were first created, so changes made since then are lost without an error:

- An item that was switched off with `set_monitoring_mode(Disabled)` reports values again.
- The sampling interval and the queue size of `modify_monitored_item()` go back to the old values. Only the new filter was kept.
- An item created with an `IndexRange` through `create_monitored_items()` gets the whole array after the reconnect, and `DiscardOldest=False` becomes `True`.

These settings are now stored and used by `recreate()`.

`modify_monitored_item(handle, ..., mod_filter_val=20)` also turned a percentage deadband into an absolute one, so a filter of 10 % became "changes of more than 20" instead of 20 %. It keeps the type now. For an item without a percentage deadband, the new value is absolute, as before.

I added tests. The full test suite passes, except `test_xml_import_companion_specifications`, which needs the nodeset submodule that I don't have here. `ruff` and `mypy` are clean.

Assisted by Claude Code
