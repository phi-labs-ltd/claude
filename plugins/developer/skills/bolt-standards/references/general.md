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

### GEN-5: Do not write change-detector tests

A test must not recompute its expected value with the same formula, constants or private fields as the code under test. If the production line is `x * factor / 10000`, then `assert_eq!(out, x * factor / 10000)` catches nothing and breaks on every refactor. Do one of these instead:

- Pin the output to a hard-coded literal for fixed inputs.
- Assert a behavioural property: monotonicity, boundedness, invariance under an orthogonal change, or continuity at a boundary.

Reading back a private field and re-running the same transform on it is the same mistake. Assert the observable output, not the internal state.

```rust
// bad
assert_eq!(bid_out, bid * factor / dec!(10000));
assert_eq!(vol, state.sigma_sq_fast.sqrt());

// good
assert_eq!(bid_out, dec!(2.4955), "expected the bid to include the spread");
```

### GEN-6: Use Conventional Commits

Start the commit title with a type, such as `feat:`, `fix:`, `build:` or `chore:`.

### GEN-7: Test with non-default, distinct values

Never use a type's default as a test input: `0`, an empty string, `false`, or the first enum variant. Code that ignores the input still produces the default, so the test passes on broken code.

Give each input a different value, so that swapped or reused arguments fail the test.

```rust
// bad
book.insert(1, 0);
assert_eq!(book.get(1), 0, "expected the inserted quantity");

let quote = Quote::new(dec!(100), dec!(100));

// good
book.insert(1, 5);
assert_eq!(book.get(1), 5, "expected the inserted quantity");

let quote = Quote::new(dec!(99.5), dec!(100.5));
```

### GEN-8: Prefer the real implementation, then a fake, then a mock

For each dependency of the code under test, pick the first of these that is practical:

1. The real implementation.
2. A fake: a lightweight working implementation, such as an in-memory store. Its owner maintains it next to the real one.
3. A mock or stub, whose behaviour is scripted inside the test.

A mock runs none of the real code, so the test keeps passing when the dependency's behaviour changes. Reach for one mainly to trigger a path that is hard to hit otherwise, such as a timeout.

### GEN-9: Do not mock types we do not own

A mock of a third-party client hard-codes our guess at its behaviour, and the guess goes stale on the next upgrade without any test failing.

Wrap the dependency in a type or trait of our own and mock that instead. Test the wrapper itself against the real dependency. The wrapper also keeps the vendor's call details out of the domain logic.

### GEN-10: Assert only what the test is about

Check the fields the behaviour changes, not the whole object. A full equality check fails whenever any unrelated field is added or changed.

Keep at most one test per type that compares the whole object, for the common case.

```rust
// bad
assert_eq!(account, Account { balance: dec!(2000), owner, created_at, tier }, "...");

// good
assert_eq!(account.balance, dec!(2000), "expected the withdrawal to reduce the balance");
```

### GEN-11: Test one scenario per unit test

A sign of a second scenario: the test calls the unit again after asserting on its output. Split it, and name each test after its scenario.

This applies to unit tests only. On-chain tests follow GEN-12.

```rust
// bad
#[test]
fn withdraw() {
    assert!(account.withdraw(dec!(5)).is_ok(), "...");
    assert!(account.withdraw(dec!(1)).is_err(), "...");
}

// good
#[test]
fn withdraws_within_balance() { ... }

#[test]
fn rejects_an_overdraw() { ... }
```

### GEN-12: Write one on-chain test per tested function

Tests that execute on-chain are slow and expensive, and leave little room to run in parallel. Set the environment up once and check all the conditions of one function in the same test, instead of paying for the setup once per condition.

### GEN-13: Aim for deterministic tests

A test should give the same result on every run, in any order, alone or with others. Where the code allows it:

- Wait for the condition itself (a channel, a notification, a paused clock), not for a fixed `sleep`.
- Pass in the clock and the source of randomness.
- Do not depend on state left by another test.

This is a goal, not a hard requirement: code that acts on-chain often has nowhere to inject these. In a review, raise it as a suggestion, not as a violation.

### GEN-14: Keep business logic pure and side effects at the edge

Write the logic (pricing, quoting, validation, selection) as functions that only read their arguments and return a value. Do the I/O (RPC, database, chain calls, clock) in a thin outer layer that fetches the data, calls the logic and applies the result.

The logic can then be tested with plain values, without fakes or mocks.

```rust
// bad
async fn notify_expired(db: &Db, mailer: &Mailer) -> Result<(), Error> {
    for user in db.users().await? {
        if user.expires_at <= Utc::now() && !user.is_trial {
            mailer.send(&user.email, EXPIRED).await?;
        }
    }
    Ok(())
}

// good
fn expired(users: &[User], cutoff: DateTime<Utc>) -> impl Iterator<Item = &User> {
    users.iter().filter(move |user| user.expires_at <= cutoff && !user.is_trial)
}

async fn notify_expired(db: &Db, mailer: &Mailer) -> Result<(), Error> {
    let users = db.users().await?;
    for user in expired(&users, Utc::now()) {
        mailer.send(&user.email, EXPIRED).await?;
    }
    Ok(())
}
```

### GEN-15: Default flags to the safe behaviour

A command that changes production or on-chain state must do nothing harmful when run with no flags. Default to a dry run that reports what would change, and require an explicit flag, such as `--execute`, to apply it.

Commands shown in documentation follow the same rule: copied as written, they must be safe.

### GEN-16: Give environment-specific settings no default

Settings that differ per environment, such as the network, RPC URL, contract addresses or output path, must be set explicitly. Fail at startup when one is missing, so a forgotten value can never silently point at another environment.

### GEN-17: Keep nesting to two levels

Handle special cases and errors first with a guard clause that returns early, so the main logic stays flat and each check sits next to its error. Move deeper loops and branches into their own function.

Keep an `if ... else` or `match` when the branches are equal alternatives of the core logic, not a special case.

```rust
// bad
if response.is_ok() {
    if response.is_authorized() {
        if !response.rows().is_empty() {
            ...
        } else {
            return Err(Error::Empty);
        }
    } else {
        return Err(Error::Unauthorized);
    }
}

// good
if !response.is_authorized() {
    return Err(Error::Unauthorized);
}
if response.rows().is_empty() {
    return Err(Error::Empty);
}
...
```
