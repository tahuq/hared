# hared design notes

These design notes explain why hared keeps its guid report report sorted, small and free of runtime dependencies.

Goal: guid report for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Byte order of UUIDs differs in some Microsoft formats, so this case is handled explicitly.
