fix(server): apply the IndexRange of monitored items

A client can subscribe to a part of an array by setting `IndexRange` in `ItemToMonitor`. The server ignores it: the item is created without an error, and every notification contains the whole array. A client that asked for element 5 gets a list instead, and it is notified when any other element changes.

Read and Write already support index ranges, this adds them to monitored items with the same functions:

- A notification contains only the requested elements, and is only sent if one of them (or the status) changes.
- If the array has no elements in the range, the item is created and `BadIndexRangeNoData` is reported in the notification. When the array grows, its values are reported (Part 4, 5.13.2).
- An invalid range is refused with `BadIndexRangeInvalid`. As in Read, that includes ranges with several dimensions, such as `1:2,0:1`, which are not supported yet. Such an item was created before and got the whole array.

Related to #635, where the server ignored the range in Read.

I added tests for client and server subscriptions. The full test suite passes, except `test_xml_import_companion_specifications`, which needs the nodeset submodule that I don't have here. `ruff` and `mypy` are clean.

Assisted by Claude Code
