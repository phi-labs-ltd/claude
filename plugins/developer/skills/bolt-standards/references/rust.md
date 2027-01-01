# Rust

## Ownership

### RUST-1: Borrow in function parameters

Take `&T`, `&str` or `&[T]` rather than `T`, `String` or `Vec<T>`, unless the function needs ownership.

### RUST-2: Do not clone to dodge the borrow checker

If a function needs ownership, require it in the signature so the caller sees the cost. Never clone inside the function to work around a borrow.

```rust
// bad
fn register(&mut self, order: &Order) {
    self.orders.push(order.clone());
}

// good
fn register(&mut self, order: Order) {
    self.orders.push(order);
}
```

### RUST-3: Clone as late as possible

When a clone is genuinely needed, delay it until the value is used, so that paths which do not need it do not pay for it.

### RUST-4: Use `try_borrow()` and `try_borrow_mut()` on `RefCell`

`borrow()` and `borrow_mut()` panic when the borrow conflicts with an existing one.

## Types and conversions

### RUST-5: Convert types with standard traits

Implement the standard trait rather than a free function or inherent method, so conversions compose with `?`, `.into()` and generic bounds.

| Conversion | Use |
| --- | --- |
| Infallible | `impl From<A> for B` |
| Fallible | `impl TryFrom<A> for B` |
| Cheap reference | `impl AsRef<T>` or `impl Deref` |
| To a display string | `impl Display` |
| From a string | `impl FromStr`, which enables `.parse()` |

Never implement `Into` or `TryInto`: implementing `From` or `TryFrom` provides them for free.

```rust
// bad
fn order_to_proto(order: Order) -> proto::Order { ... }

// good
impl From<Order> for proto::Order { ... }
```

If the orphan rule blocks the impl because both types are foreign, first try to move one of the structs and its `From` or `TryFrom` impl into the same crate, so they are declared together. Use a conversion function only as a last resort, when neither type can be moved, such as when both come from third-party crates.

### RUST-6: Implement `Default` for default values

Use `impl Default` (or derive it), not a constructor such as `fn empty()`.

### RUST-7: Parse, don't validate

Convert unvalidated input into a validated type at the boundary, so the rest of the code cannot hold bad data.

```rust
// bad
fn send(to: &str) -> Result<(), Error> {
    validate_email(to)?;
    ...
}

// good
let to: Email = raw.parse()?;

fn send(to: &Email) -> Result<(), Error> { ... }
```

## API design

### RUST-8: Accept flexible parameters at API boundaries

Prefer `impl AsRef<Path>`, `impl Read` or `impl Write` to concrete types, and take iterators as in RUST-53. Use `impl Into<String>` only when the function needs to own the string, otherwise borrow (see RUST-1).

### RUST-9: Use a builder for complex construction

Setters are infallible and `#[must_use]`. Validate once, in `.build() -> Result<T, E>`.

### RUST-125: Do no I/O in constructors

`new`, `Default::default` and `build` do no I/O and start nothing: no file or environment reads, no network connection, no chain call, no `tokio::spawn`. Computing a field from the arguments is fine.

Put that work in an explicit method. A named constructor that says what it does, such as `connect` or `load`, may do I/O and return `Self`. Call it at startup, and have the types that hold the logic take the connected value.

A type whose `new` does I/O cannot be built in a unit test, and hides where it can fail or be cancelled.

```rust
// bad
impl Feeder {
    pub fn new(config_path: &Path) -> Result<Self, Error> {
        let config = Config::load(config_path)?;
        let client = block_on(Client::connect(&config.rpc_url))?;
        tokio::spawn(poll(client.clone()));
        Ok(Self { client })
    }
}

// good
impl Feeder {
    pub fn new(client: Client) -> Self {
        Self { client }
    }

    pub async fn run(&self, cancel: CancellationToken) -> Result<(), Error> { ... }
}
```

### RUST-10: Mark `#[must_use]` where ignoring the result is likely a bug

This applies to both functions and types.

### RUST-11: Derive the standard traits on public types

Every public type implements `Debug`. Also derive `Clone` and `PartialEq`, and `Eq`, `Hash` and `Default` where sensible.

### RUST-12: Redact sensitive fields in `Debug`

A derived `Debug` prints every field, so implement it by hand or wrap the field in a redacting type (see RUST-94).

### RUST-13: Implement `Display` for user-readable types

### RUST-14: Mark public types that may grow `#[non_exhaustive]`

This applies to enums and structs.

### RUST-15: Seal traits that must not be implemented externally

### RUST-16: Expose each public item through one canonical path

Re-export the public surface with `pub use` at the crate root, and keep the modules behind it private.

### RUST-17: Restrict visibility deliberately

Use `pub(crate)` for internal APIs and `pub(super)` for parent-only items.

## Dispatch

### RUST-18: Default to static dispatch

Use `impl Trait` or `<T: Trait>`, which has no runtime cost. Use `Box<dyn Trait>` or `Arc<dyn Trait>` only when runtime polymorphism is required: heterogeneous collections, plugin architectures, or stable public API boundaries.

### RUST-19: Prefer `&dyn Trait` over `Box<dyn Trait>` when ownership is not needed

### RUST-20: Share trait objects across threads as `Arc<dyn Trait + Send + Sync>`

### RUST-21: Do not box prematurely inside structs

Use generic fields, unless the struct meets one of the cases for dynamic dispatch in RUST-18.

### RUST-22: Keep traits used as `dyn` object-safe

- Methods take `&self`, `&mut self` or `self`.
- Methods are not generic, not `async`, and do not return `Self` or `impl Trait`.
- The trait does not require `Self: Sized`. Put `where Self: Sized` on a single method to exclude it from the trait object instead.

## Naming

### RUST-23: Use the standard casing

| Item | Casing |
| --- | --- |
| Types, traits, variants | `UpperCamelCase` |
| Functions, methods, modules | `snake_case` |
| Constants, statics | `SCREAMING_SNAKE_CASE` |

### RUST-24: Name conversion methods by cost and ownership

When no standard trait fits (see RUST-5), use these prefixes:

| Prefix | Meaning | Example |
| --- | --- | --- |
| `as_` | Free, borrow to borrow | `as_str` |
| `to_` | Expensive or allocating | `to_string` |
| `into_` | Consumes and transfers ownership | `into_bytes` |

### RUST-25: Do not prefix getters with `get_`

Use `fn len(&self)`, not `fn get_len(&self)`.

### RUST-26: Name booleans as predicates

Start with `is_`, `has_`, `can_` or `should_`.

### RUST-27: Use the standard iterator names

Name the methods `iter()`, `iter_mut()` and `into_iter()`. Name an iterator type after the method that returns it, such as `Windows` from `windows()`.

### RUST-28: Treat acronyms as words

Use `HttpServer`, not `HTTPServer`.

### RUST-29: Keep identifiers to two words or fewer

Test names are exempt.

### RUST-30: Avoid weasel words in names

`Manager`, `Service`, `Factory` and `Util` say nothing about what a type does. Names generated from Protobuf services are exempt.

### RUST-31: Give lifetimes meaningful names

Use names such as `'src` or `'ctx`, not just `'a`.

### RUST-32: Shadow a variable when transforming it

Write `let x = x.parse()?;` rather than inventing a second name, so the old value cannot be used by mistake.

## Comments

### RUST-33: Do not write doc comments (`///`, `//!`)

This includes public items. Where GEN-1 allows a comment, use `//`.

## Errors and panics

### RUST-34: Return `Result<T, E>` from any fallible function

Expected failures, such as bad input, I/O or network errors, are `Err`, not panics.

### RUST-35: Use `thiserror` for library and crate error types

```rust
#[derive(Debug, thiserror::Error)]
pub enum MyError {
    #[error("invalid data: {0}")]
    InvalidData(String),
    #[error(transparent)]
    Io(#[from] std::io::Error),
}
```

### RUST-36: Preserve error source chains

Use `#[from]` or `#[source]` so callers can walk `err.source()`.

### RUST-37: Write error messages in lowercase without trailing punctuation

Use "invalid header", not "Invalid header.", because messages compose into chains.

### RUST-38: Propagate with `?`, log with `inspect_err`, transform with `map_err`

Use `inspect_err` where the error is handled rather than propagated, so it is logged only once (see RUST-93).

```rust
let config = load_config(path).map_err(Error::Config)?;

let cached = cache
    .read(key)
    .inspect_err(|e| tracing::warn!(error = ?e, "cache read failed, recomputing"))
    .ok();
```

### RUST-126: Change state only after every fallible step has succeeded

In a function that can fail, do the fallible work into local variables first, then update `&mut self` or the caller's value. After the first update, there is no `?` and no `.await`: a dropped future stops at an `.await` just as an error stops at a `?` (see RUST-77). On `Err`, the state is then exactly as it was.

Move and Solidity roll back on an abort or revert. A Rust service does not, so a half-updated book, nonce or balance silently diverges from the chain.

Exception: where an update must be visible while the call runs, such as a reserved nonce or balance, undo it on `Err`.

```rust
// bad
self.balance = self.balance.checked_sub(amount).ok_or(Error::InsufficientBalance)?;
let fee = self.fees.quote(amount)?;
self.pending.push(Transfer::new(amount, fee));

// good
let balance = self.balance.checked_sub(amount).ok_or(Error::InsufficientBalance)?;
let fee = self.fees.quote(amount)?;
self.balance = balance;
self.pending.push(Transfer::new(amount, fee));
```

### RUST-127: Never discard an error silently

Every `Err` is returned, logged where it is handled (see RUST-38), or turned into a value the code then acts on. Do not throw one away, for example with `let _ =`, an unused `.ok()`, or a fallback such as `.unwrap_or_default()` that hides it. A swallowed error leaves the service running on state it wrongly believes changed.

Turning an expected failure into an `Option` or a branch that the code handles is fine (see RUST-43, RUST-45 and RUST-46).

There are no exceptions. Even a failed `send` on a channel whose receiver is gone is acknowledged, for example with a log.

```rust
// bad
let _ = client.submit(tx).await;
let cached = cache.read(key).unwrap_or_default();

// good
client.submit(tx).await?;
let cached = cache
    .read(key)
    .inspect_err(|e| tracing::warn!(error = ?e, "cache read failed, recomputing"))
    .ok();
```

### RUST-39: Make async errors `Send + Sync + 'static`

This lets spawned tasks return them, and callers box them as `dyn Error + Send + Sync`.

### RUST-40: Panic on detected programming bugs

When an invariant is broken and the code cannot act on it at runtime, use `panic!` or `unreachable!` rather than an error the caller has to launder.

### RUST-41: State what went wrong in panic messages

Include the relevant values.

```rust
// bad
panic!("invalid state");

// good
panic!("filled amount {filled} exceeds order size {size} for order {id}");
```

### RUST-42: Never use `unwrap()` or `expect()` in production code

Reserve them for tests and provably impossible cases.

Exception: `lock().unwrap()`, `read().unwrap()` and `write().unwrap()` on `std::sync` locks are fine. They only fail when another thread panicked while holding the lock, which is a bug (see RUST-40).

## Control flow

### RUST-43: Prefer combinators over manual matching

Use `map`, `and_then` and `unwrap_or_default` where they read better than a `match` or `if let` chain. Convert between `Option` and `Result` with `.ok()`, `.ok_or()` and `.ok_or_else()`, never with a `match`.

```rust
// bad
match parse(input) {
    Ok(t) => Some(t),
    Err(_) => None,
}

// good
parse(input).ok()
```

### RUST-44: Use `*_else` variants when the fallback allocates or calls a function

The plain variants evaluate the fallback even when it is not needed.

| Bad | Good |
| --- | --- |
| `unwrap_or(expensive_call())` | `unwrap_or_else(\|\| expensive_call())` |
| `ok_or(format!(...))` | `ok_or_else(\|\| format!(...))` |
| `map_or(expensive_default(), \|v\| ...)` | `map_or_else(\|\| expensive_default(), \|v\| ...)` |

### RUST-45: Use `let ... else` for early returns

It keeps the happy path flat and readable. On a `Result` it discards the original error, so use `?` when the error should be propagated (see RUST-38).

```rust
let Some(price) = book.best_price() else {
    return Ok(None);
};
```

### RUST-46: Use `if let ... else` when the else branch needs computation

```rust
if let Ok(price) = cache.get(pair) {
    publish(price);
} else {
    let price = compute_price(pair)?;
    cache.insert(pair, price);
    publish(price);
}
```

### RUST-47: Use `match` for inner patterns and nested results

Use it when matching on inner types, or when transforming `Result<T, E>` into `Result<Option<U>, E>`.

```rust
match fetch(id) {
    Ok(order) => Ok(Some(order.price)),
    Err(Error::NotFound) => Ok(None),
    Err(e) => Err(e),
}
```

## Iterators

### RUST-48: Prefer iterators for collection transforms

Use iterator chains rather than index loops. The compiler can fuse a chain into a single tight loop and avoid bounds checks. Iterators are lazy, so nothing runs until a consumer such as `.collect()`, `.sum()` or `.for_each()` is called.

### RUST-49: Prefer `for` for early exits and simple side effects

Use a `for` loop when the body needs `break`, `continue` or `return`, or only performs side effects.

### RUST-50: Prefer `.iter()` over `.into_iter()`

Use `.into_iter()` only when the collection needs to be consumed.

### RUST-51: Use `.cloned()` or `.copied()` at the end of an iterator chain

Do not use `.map(|x| x.clone())`. At the end of the chain, only the items that survive filtering are cloned.

```rust
// bad
orders.iter().map(|o| o.clone()).filter(|o| o.is_open()).collect()

// good
orders.iter().filter(|o| o.is_open()).cloned().collect()
```

### RUST-52: Use `.enumerate()` instead of a manual counter

### RUST-53: Do not collect into an intermediate `Vec`

Pass the iterator directly to the next step.

```rust
// bad
fn process(items: Vec<Item>) { ... }
process(orders.iter().map(to_item).collect());

// good
fn process(items: impl Iterator<Item = Item>) { ... }
process(orders.iter().map(to_item));
```

### RUST-54: Use `.sum()` instead of a summing `.fold()`

Do not write `.fold(0, |acc, x| acc + x)`. Where the total can overflow, use `try_fold` with `checked_add` (see RUST-65).

## Collections and allocation

### RUST-55: Default to `Vec` for sequences

Use `VecDeque` for queues and deques. Avoid `LinkedList`.

### RUST-56: Choose the map by access pattern

| Need | Map |
| --- | --- |
| Fast, unordered access | `HashMap` |
| Sorted keys or range queries | `BTreeMap` |
| Insertion order | `IndexMap` (from the `indexmap` crate) |

### RUST-128: Never depend on the iteration order of a `HashMap` or `HashSet`

The order changes from one process to the next. Do not let output, a test assertion, a hash, a signature or the contents of a transaction depend on it. Sort the items first, or use a `BTreeMap` or `IndexMap`.

```rust
// bad
let ids: Vec<_> = orders.keys().collect();
let signature = signer.sign(&ids);

// good
let mut ids: Vec<_> = orders.keys().collect();
ids.sort_unstable();
let signature = signer.sign(&ids);
```

### RUST-57: Use sets for membership tests and deduplication

Use `HashSet` or `BTreeSet`, not a linear `Vec::contains`.

### RUST-58: Use `BinaryHeap` for priority queues and repeated max extraction

### RUST-59: Use the `Entry` API

It does one lookup instead of the two needed by `contains_key` followed by `insert`.

```rust
// bad
if !books.contains_key(&pair) {
    books.insert(pair, Book::new());
}

// good
books.entry(pair).or_insert_with(Book::new);
```

### RUST-60: Pre-size collections

Use `Vec::with_capacity(n)` or `HashMap::with_capacity(n)` when the size is known or can be estimated.

### RUST-61: Reuse allocations

- Call `.clear()` on a buffer and reuse it across loop iterations.
- Use `x.clone_from(&src)` instead of `*x = src.clone()`.
- Use `drain(..)` to empty a collection while keeping its capacity.

### RUST-62: Avoid `format!` in hot paths

Use a string literal when the text is static, or `write!` into an existing buffer.

### RUST-63: Store frequently read immutable data as `Box<[T]>` or `Arc<str>`

Use these instead of `Vec<T>` or `String`, which carry spare capacity that is never used.

## Numbers

### RUST-64: Use `rust_decimal` for decimal arithmetic

Always use `Decimal`, not floating point, which cannot represent values such as 0.1 exactly. Its plain operators panic on overflow and division by zero, so RUST-65 applies to it too. RUST-67 and RUST-68 cover floats that a third-party API forces on us.

```rust
// bad
let fee = amount * 0.0025_f64;

// good
let fee = amount.checked_mul(dec!(0.0025)).ok_or(Error::Overflow)?;
```

### RUST-65: Handle overflow explicitly

Where arithmetic can exceed its bounds, use `checked_*`, `saturating_*`, `wrapping_*` or `overflowing_*`. Never rely on the overflow panic, which only debug builds have by default.

### RUST-66: Never use `as` for narrowing casts

It silently truncates. Use `TryFrom` for narrowing, such as `u64::try_from(x)?`, and `From` for lossless widening.

### RUST-67: Never compare floats with `==`

Compare against a tolerance.

### RUST-68: Order and sort floats with `total_cmp`

### RUST-69: Forbid zero with `NonZero` types

Use `NonZeroUsize` and friends when zero is invalid. They also make `Option` free: `Option<NonZeroUsize>` is the size of a `usize`.

### RUST-70: Bound values with `.clamp(min, max)`

Use it instead of chaining `min` and `max`. It panics if `min > max`, so validate bounds that come from input or config.

Use it on values the code computed, not on a caller's argument to make it valid (see GEN-21).

## Concurrency

### RUST-71: Define a lock order

When code takes more than one lock, always take them in the same order to prevent deadlocks.

### RUST-72: Use atomics for shared primitives

Use `AtomicBool` or `AtomicUsize`, not a `Mutex` around a `bool` or `usize`.

### RUST-73: Choose the memory ordering deliberately

| Ordering | Use for |
| --- | --- |
| `Relaxed` | Standalone values, such as counters, that do not guard other data |
| `Acquire` / `Release` | Publishing data from one thread to another |
| `SeqCst` | Cases that need one global order across several atomics |

## Async

### RUST-74: Keep CPU-bound work synchronous

Async is for I/O. From async code, move CPU-bound work off the runtime with `tokio::task::spawn_blocking` or a dedicated thread pool. RUST-75 covers loops that mix some CPU work with awaits.

### RUST-75: Yield in CPU-heavy async loops

Add `yield_now().await` points to long-running loops that do heavy CPU work between awaits, so that other tasks are scheduled fairly. Loops that await Tokio's own channels, sockets or timers do not need it, because Tokio already makes those yield.

### RUST-76: Run independent futures concurrently

Use `join!` or `try_join!` to wait for all of them, and `select!` to race them.

### RUST-77: Use only cancellation-safe futures in `select!` branches

Losing the race drops the future mid-flight, along with any data it has buffered.

### RUST-78: Never hold a `Mutex` or `RwLock` guard across an `.await`

Limit the guard to its own scope, or use `tokio::sync::Mutex` when the lock must span awaits.

```rust
let price = {
    let book = self.book.lock().unwrap();
    book.best_price()
};
publish(price).await?;
```

### RUST-79: Use bounded channels

`mpsc::channel(n)` gives backpressure. An unbounded channel is an OOM waiting to happen.

### RUST-80: Choose the channel by communication pattern

| Pattern | Channel |
| --- | --- |
| Queue | `mpsc` |
| Request/response | `oneshot` |
| Pub-sub | `broadcast` |
| Latest value | `watch` |

### RUST-81: Manage dynamic sets of spawned tasks with `JoinSet`

### RUST-82: Shut down gracefully with `CancellationToken`

### RUST-83: Use native `async fn` in traits

It is stable since Rust 1.75. Use `#[async_trait]` only when `dyn` dispatch is needed.

Exception: `async fn` in a trait cannot promise a `Send` future, so in a public trait spell out the return type to satisfy RUST-84.

```rust
pub trait PriceSource {
    fn price(&self, pair: &Pair) -> impl Future<Output = Result<Price, Error>> + Send;
}
```

### RUST-84: Make public async types and futures `Send`

This lets them work with multi-threaded runtimes.

## Macros

### RUST-85: Avoid macros unless necessary

Prefer functions and generics.

### RUST-86: Make macro input look like Rust

## Serde

### RUST-87: Choose the enum representation deliberately

It is a wire-format commitment.

| Representation | Attribute |
| --- | --- |
| Externally tagged | None (default) |
| Internally tagged | `#[serde(tag = "type")]` |
| Adjacently tagged | `#[serde(tag = "type", content = "data")]` |
| Untagged | `#[serde(untagged)]` |

### RUST-88: Match external naming with `rename_all`

Use `#[serde(rename_all = "camelCase")]` rather than giving the Rust fields non-standard names.

## Logging

### RUST-89: Use `tracing` for production diagnostics

Never use `println!` or `eprintln!`, except for the output of a CLI and `cargo::` directives in `build.rs`.

### RUST-90: Record structured fields, not interpolated strings

Structured events can be filtered and parsed by machines.

```rust
// bad
tracing::warn!("login failed for {id}");

// good
tracing::warn!(user_id = %id, "login failed");
```

### RUST-91: Attach context with `#[tracing::instrument]` or spans

Do this for async tasks and request handlers.

### RUST-92: Log at info and error level through `#[instrument]`

Avoid explicit `tracing::info!` and `tracing::error!` calls. Explicit `warn!` and `debug!` calls are fine. A bare `#[instrument]` only opens a span, so add `ret` to log the return value at info level, or `err` to log a returned error at error level.

```rust
#[tracing::instrument(skip_all, fields(order_id = %order.id), ret, err(Debug))]
async fn submit(order: Order) -> Result<Receipt, Error> { ... }
```

### RUST-93: Log each error exactly once, with its full source chain

Log it at the level where it is handled. With `#[instrument]`, put `err` only on that outermost function, because each nested `err` logs the error again. Use `err(Debug)`, because plain `err` prints only the top-level message.

### RUST-94: Never log secrets or PII

Redact them, for example with the `secrecy` crate. `#[instrument]` records every argument by default, so use `skip_all` and list the safe ones in `fields(...)`. Leave out `ret` when the return value is sensitive.

## Testing

### RUST-95: Run tests with `cargo nextest`

Use `cargo nextest run`, locally and in CI, not `cargo test`. It runs each test in its own process, so tests cannot affect each other through global state.

### RUST-96: Structure tests as Arrange, Act, Assert

### RUST-97: Group tests in `mod` blocks named after the unit under test

```rust
#[cfg(test)]
mod tests {
    mod process {
        #[test]
        fn rejects_empty_input() { ... }
    }
}
```

### RUST-98: Keep unit tests in the same module as the code

Focus them on edge cases and errors. They can reach `pub(crate)` and `pub(super)` items there, but must not use private ones (see RUST-121).

### RUST-99: Put integration tests in `tests/`

They use only the public API, and may depend on external state.

### RUST-121: Test only through the public API

Here the public API is every item of the code under test that has a visibility modifier: `pub`, `pub(crate)` or `pub(super)`. A test never calls a private function of the code under test or reads one of its private fields, even though a test in the same module can. Tests of private items break on every refactor, even when the behaviour is unchanged.

Helpers that belong to the test itself, such as a private `fn setup()`, are fine (GEN-26 still applies).

Do not add a visibility modifier to an item in place just to test it (see RUST-17). If a private function is too hard to exercise from outside, it is a unit of its own: move it into its own module or type with a public API, and test it there.

```rust
fn round_tick(price: Decimal) -> Decimal { ... }

impl Quoter {
    pub fn quote(&self, price: Decimal) -> Quote { ... }
}

// bad
#[test]
fn rounds_half_up() {
    assert_eq!(round_tick(dec!(1.25)), dec!(1.3), "expected half to round up");
}

// good
#[test]
fn quotes_on_the_tick() {
    let quote = Quoter::new(dec!(0.1)).quote(dec!(1.25));
    assert_eq!(quote.price, dec!(1.3), "expected the price to round half up to the tick");
}
```

### RUST-100: Use the right test tool

| Purpose | Tool |
| --- | --- |
| Async tests | `#[tokio::test]` |
| Property-based tests of parsers and invariants | `proptest` |
| Exhaustive tests of lock-free or concurrent code | `loom` |
| Benchmarks | `criterion` |

### RUST-101: Depend on traits where a mock is needed

Take the trait rather than the concrete type. `mockall` can generate the mock. Use a mock only where GEN-8 and GEN-9 allow one.

### RUST-102: Expose mocks through a `test-utils` feature

Gate mock implementations behind it, so downstream crates can use them in their tests without shipping them in production builds.

### RUST-103: Give every assertion a failure message

`assert!` and `assert_eq!` should describe the actual and expected state.

```rust
assert_eq!(book.depth(), 2, "expected both orders to rest in the book: {book:?}");
```

### RUST-120: Build unit test inputs with `TestSample`

Create inputs with `TestSample::sample()` from `bolt-sdk-testing`, then override the fields the test is about with `with_*` setters. The fields the test does not care about keep their sample values.

`sample()` is not `Default` (see RUST-6): `Default` holds the production default, and a sample holds realistic test values for a type that may have no sensible default at all.

```rust
let config = GrpcServerConfig::sample().with_port(50443u16);
```

### RUST-122: Set every value a test asserts on in the test body

Never assert on a value that only `sample()` sets. If the assertion depends on it, set it with a `with_*` setter, so the test shows where the expected value comes from.

```rust
// bad
let config = GrpcServerConfig::sample();
assert_eq!(server(&config).port(), 50051, "expected the configured port");

// good
let config = GrpcServerConfig::sample().with_port(50443u16);
assert_eq!(server(&config).port(), 50443, "expected the configured port");
```

### RUST-123: Gate `TestSample` and its setters behind `test-utils`

A type used with RUST-120 needs an `impl TestSample` and `with_*` setters derived with `derive_setters`. Gate both with `any(test, feature = "test-utils")`: the crate's own unit tests then see them without the feature, and other crates get them by enabling it.

Put the `impl TestSample` in the crate that defines the type. `bolt-sdk-testing` holds the impls for the SDK's own types, so those types can only be sampled from outside their crate, in `tests/` or in another crate.

```rust
#[cfg_attr(any(test, feature = "test-utils"), derive(Setters))]
#[cfg_attr(any(test, feature = "test-utils"), setters(prefix = "with_", into))]
pub struct BookConfig { ... }

#[cfg(any(test, feature = "test-utils"))]
impl TestSample for BookConfig {
    fn sample() -> Self { ... }
}
```

```toml
[dependencies]
bolt-sdk-testing = { version = "2", registry = "kellnr", optional = true }
derive_setters = { version = "0.1", optional = true }

[dev-dependencies]
bolt-sdk-testing = { version = "2", registry = "kellnr" }
derive_setters = "0.1"

[features]
test-utils = ["dep:bolt-sdk-testing", "dep:derive_setters"]
```

### RUST-104: Test error messages with `err.to_string()` when the error is not `PartialEq`

### RUST-105: Show logs in tests with `tracing-test`

Never set up a `tracing` subscriber by hand in a test. Put `#[traced_test]` below `#[test]` or `#[tokio::test]`, and a failing test prints its logs down to trace level.

Each file in `tests/` is compiled as its own crate, and by default only logs from the test's own crate are captured. When a crate has tests there, enable `no-env-filter`, or they will not see any logs from the code under test:

```toml
[dev-dependencies]
tracing-test = { version = "0.2", features = ["no-env-filter"] }
```

This also prints the logs of every dependency. In a workspace, Cargo unifies features, so once one crate enables it, it applies to all crates tested together. Do not write tests that rely on dependency logs being hidden.

### RUST-106: Assert explicit `tracing` calls

When adding an explicit `tracing` call, test that it logs the expected message and fields.

```rust
#[test]
#[traced_test]
fn warns_on_failed_login() {
    login("alice");

    assert!(logs_contain("login failed"), "expected a failed login warning");
    assert!(logs_contain("user_id=alice"), "expected the user ID as a field");
}
```

`logs_contain` only sees logs inside the test's span, and a spawned task does not inherit it. Attach the span where the task is spawned, which also keeps the caller's context on production logs:

```rust
use tracing::Instrument;

// bad
tokio::spawn(async move { login(&id) });

// good
tokio::spawn(async move { login(&id) }.in_current_span());
```

## Project structure

### RUST-107: Keep `main.rs` minimal

It parses arguments and calls into `lib.rs`, where the testable logic lives.

### RUST-108: Put multiple binaries in `src/bin/`

### RUST-109: Organize modules by feature or domain, not by kind

Use `network/`, not `structs/` and `traits/`.

### RUST-110: Use a workspace for multi-crate repos

Put the crates in a flat `crates/` directory. Centralize versions in `[workspace.dependencies]` and lints in `[workspace.lints]`. Each crate opts into the lints:

```toml
[lints]
workspace = true
```

### RUST-111: Prefer more, smaller crates

They compile faster and prevent cyclic dependencies.

### RUST-112: Declare `rust-version` and verify it in CI

### RUST-113: Use the latest stable edition for new crates

### RUST-114: Keep `build.rs` minimal, deterministic and idempotent

### RUST-115: Avoid global state in libraries

Do not use statics or thread-locals where a consistent view matters for correctness.

### RUST-124: Pass collaborators in, never read them from a global

A function or type receives its clients, stores, signers and settings as parameters or fields (see GEN-19 for how much to pass). It never reads them from a `static`, `OnceLock`, `LazyLock`, `lazy_static!` or thread-local, and reads environment variables only at startup. This applies to services as well as libraries. See RUST-115 for other global state.

A global cannot be swapped for a fake (see GEN-8), and nothing in a signature shows that the code behind it can sign or send a transaction.

Exceptions:

- One-way sinks that the code only writes to: `tracing` and metrics.
- Constant data, such as a compiled regex or a lookup table.

```rust
// bad
static CLIENT: OnceLock<SuiClient> = OnceLock::new();

async fn submit(tx: Transaction) -> Result<Digest, Error> {
    CLIENT.get().ok_or(Error::NotConnected)?.execute(tx).await
}

// good
async fn submit(submitter: &impl Submitter, tx: Transaction) -> Result<Digest, Error> {
    submitter.submit(tx).await
}
```

## Lints

### RUST-116: Always run clippy with warnings denied

```bash
cargo clippy --all-targets --all-features --locked -- -D warnings
```

This includes the `clippy::perf` lints, which warn by default. For performance feedback alone, run `cargo clippy -- -D clippy::perf`.

### RUST-117: Never silence warnings with `#[allow(...)]`

Use `#[expect(...)]` with a reason. It also warns once the suppression is no longer needed.

```rust
#[expect(clippy::large_enum_variant, reason = "short-lived, never stored in a collection")]
```

### RUST-118: Enforce the key lints

`needless_borrow`, `clone_on_copy` and `large_enum_variant` are on by default, so do not turn them off. The three below are off by default, so RUST-116 only catches them once they are enabled in `Cargo.toml`:

```toml
[lints.clippy]
redundant_clone = "warn"
needless_collect = "warn"
map_unwrap_or = "warn"
```

In a workspace, put them under `[workspace.lints.clippy]` instead (see RUST-110).

### RUST-119: Never write `unsafe` code

There are no exceptions, and a `// SAFETY:` comment does not make it acceptable. Use a safe API or a well-maintained crate that wraps the unsafe part. Forbid it in `Cargo.toml`, which also stops `#[allow]` and `#[expect]` from overriding it:

```toml
[lints.rust]
unsafe_code = "forbid"
```

In a workspace, put it under `[workspace.lints.rust]` instead (see RUST-110).

`std::env::set_var` is `unsafe` since the 2024 edition, so pass configuration into the code under test rather than setting environment variables.
