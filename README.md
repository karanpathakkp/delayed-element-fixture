# delayed-element-fixture

Test page for wait timing: the status element changes from `Processing` to `Completed`, and a `Continue` button appears, 15 seconds after page load.

- Wait 16s, then assert "Completed" → passes
- Wait 10s, then assert "Completed" → fails (still "Processing")

`?delay=N` changes the delay to N seconds.
