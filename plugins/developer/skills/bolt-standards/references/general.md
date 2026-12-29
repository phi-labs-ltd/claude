# General

Rules for every language.

### GEN-1: Only comment on surprises from third-party dependencies

Make code self-documenting through naming and structure. Add a comment only when a third-party dependency forces something on the code that a reader would not expect:

- A hidden constraint
- A subtle invariant
- A workaround for a specific bug
- Surprising behaviour

Never write such a comment about code in our own repo. If our code needs a workaround or an explanation, fix that code instead.

Do not add comments that narrate the current change ("now handles X") or label sections (`// helpers`).

Exceptions:

- Protobuf, where comments are mandatory (see PROTO-56).
- NatSpec on `external` and `public` Solidity functions, which ends up in the ABI documentation and block explorers.

### GEN-2: Do not keep commented-out code

### GEN-3: Do not write `TODO`s in code

Code should not care about future features, which we may never build. This also covers `FIXME` and similar markers.

Create a Linear ticket for the follow-up work instead, and link it and the PR to each other: the ticket in the PR description on GitHub, and the PR on the Linear ticket. If you cannot create the ticket, give the user its title and description.

### GEN-4: Use the language's own constructs

Where the language has a standard trait, interface or construct for the job, use it instead of a bespoke equivalent. Readers already know how the standard one behaves.
