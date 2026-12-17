# papot design notes

These design notes explain why papot keeps its bounce scan report sorted, small and free of runtime dependencies.

Covers bounce scan for email addresses and headers. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A valid syntax says nothing about whether the mailbox exists, so this case is handled explicitly.
