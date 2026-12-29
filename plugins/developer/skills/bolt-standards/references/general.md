# General

Rules for every language.

### Only comment a non-obvious why

Make code self-documenting through naming and structure. A comment earns its place only by explaining a hidden constraint, a subtle invariant, a workaround for a specific bug, or behaviour that would surprise a reader. Comments that restate the code go stale as soon as it changes.

Do not add comments that narrate the current change ("now handles X"), label sections (`// helpers`), or keep dead code around. A `TODO` needs an owner or a ticket.

### Use the language's own constructs

Where the language has a standard trait, interface or construct for the job, use it instead of a bespoke equivalent. Readers already know how the standard one behaves.
