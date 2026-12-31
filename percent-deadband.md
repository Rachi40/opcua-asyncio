feat(server): support percent deadbands

The server accepts a `DataChangeFilter` with a percent deadband, but doesn't apply it. It logs "DeadbandType Percent is not implemented !" and reports every change, so a client that asked for changes of at least 10 % is notified about all the noise of a sensor.

The deadband is now applied as described in Part 8, 7.2: a change is reported if it is larger than `DeadbandValue` percent of the span of the `EURange` property of the variable.

```python
var = await objects.add_variable(idx, "Temperature", 0.0)
await var.add_property(0, "EURange", ua.Range(-50.0, 150.0))
await sub.deadband_monitor(var, 10.0, deadbandtype=ua.DeadbandType.Percent)  # changes of more than 20
```

- `EURange` is read when a value changes, so a new range takes effect immediately.
- For arrays, one element that exceeds the deadband is enough, as for absolute deadbands.
- A `DeadbandValue` outside 0 to 100 is refused with `BadDeadbandFilterInvalid`, when an item is created or modified.
- The specification doesn't say what to do if a variable has no `EURange`. I kept what happens now: every change is reported and a warning is logged. If you prefer to refuse such an item with `BadMonitoredItemFilterUnsupported`, that is a small change.

I added tests for client and server subscriptions. The full test suite passes, except `test_xml_import_companion_specifications`, which needs the nodeset submodule that I don't have here. `ruff` and `mypy` are clean.

Assisted by Claude Code
