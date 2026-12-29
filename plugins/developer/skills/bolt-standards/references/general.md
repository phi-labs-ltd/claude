# General

Rules for every language.

### GEN-1: Only comment a non-obvious why

Make code self-documenting through naming and structure. A comment earns its place only by explaining a hidden constraint, a subtle invariant, a workaround for a specific bug, or behaviour that would surprise a reader. Comments that restate the code go stale as soon as it changes.

Do not add comments that narrate the current change ("now handles X") or label sections (`// helpers`).

Exceptions:

- Protobuf, where comments are mandatory (see PROTO-56).
- NatSpec on `external` and `public` Solidity functions, which ends up in the ABI documentation and block explorers.

### GEN-2: Do not keep commented-out code

### GEN-3: Give every `TODO` an owner or a ticket

### GEN-4: Use the language's own constructs

Where the language has a standard trait, interface or construct for the job, use it instead of a bespoke equivalent. Readers already know how the standard one behaves.
