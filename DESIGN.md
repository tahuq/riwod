# riwod design notes

These design notes explain why riwod keeps its iframe sandbox report sorted, small and free of runtime dependencies.

Goal: iframe sandbox for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Heading levels are often skipped, which hurts navigation for screen readers, so this case is handled explicitly.
