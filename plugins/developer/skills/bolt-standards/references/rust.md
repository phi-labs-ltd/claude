# Rust

## Types and conversions

### RUST-1: Convert types with standard traits

Implement the standard trait rather than a free function or inherent method, so conversions compose with `?`, `.into()` and generic bounds.

| Conversion | Use |
| --- | --- |
| Infallible | `impl From<A> for B` |
| Fallible | `impl TryFrom<A> for B` |
| Cheap reference | `impl AsRef<T>` or `impl Deref` |
| To a display string | `impl Display` |
| From a string | `impl FromStr` |

```rust
// bad
fn order_to_proto(order: Order) -> proto::Order { ... }

// good
impl From<Order> for proto::Order { ... }
```

Exception: the orphan rule blocks the impl because both types are foreign.

### RUST-5: Implement `Default` for default values

Use `impl Default` (or derive it), not a constructor such as `fn empty()`.

## Comments

### RUST-2: No module-level doc comments

Do not write `//!` comments.

## Ownership

### RUST-7: Borrow in function parameters

Take `&T`, `&str` or `&[T]` rather than `T`, `String` or `Vec<T>`, unless the function needs ownership.

### RUST-6: Do not clone to dodge the borrow checker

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

### RUST-8: Clone as late as possible

When a clone is genuinely needed, delay it until the value is used, so that paths which do not need it do not pay for it.

### RUST-9: Use `.cloned()` or `.copied()` at the end of an iterator chain

Do not use `.map(|x| x.clone())`. At the end of the chain, only the items that survive filtering are cloned.

```rust
// bad
orders.iter().map(|o| o.clone()).filter(|o| o.is_open()).collect()

// good
orders.iter().filter(|o| o.is_open()).cloned().collect()
```

## Errors and panics

### RUST-20: Return `Result<T, E>` from any fallible function

Expected failures, such as bad input, I/O or network errors, are `Err`, not panics.

### RUST-21: Panic on detected programming bugs

When an invariant is broken and the code cannot act on it at runtime, use `panic!` or `unreachable!` rather than an error the caller has to launder.

### RUST-22: State what went wrong in panic messages

Include the relevant values.

```rust
// bad
panic!("invalid state");

// good
panic!("filled amount {filled} exceeds order size {size} for order {id}");
```

### RUST-13: Never use `unwrap()` or `expect()` in production code

Reserve them for tests and provably impossible cases.

Exception: `lock().unwrap()`, `read().unwrap()` and `write().unwrap()` on `std::sync` locks are fine. They only fail when another thread panicked while holding the lock, which is a bug (see RUST-21).

### RUST-23: Use `thiserror` for library and crate error types

```rust
#[derive(Debug, thiserror::Error)]
pub enum MyError {
    #[error("invalid data: {0}")]
    InvalidData(String),
    #[error(transparent)]
    Io(#[from] std::io::Error),
}
```

### RUST-24: Preserve error source chains

Use `#[from]` or `#[source]` so callers can walk `err.source()`.

### RUST-25: Write error messages in lowercase without trailing punctuation

Use "invalid header", not "Invalid header.", because messages compose into chains.

### RUST-26: Propagate with `?`, log with `inspect_err`, transform with `map_err`

```rust
let config = load_config(path)
    .inspect_err(|e| tracing::error!(error = %e, "failed to load config"))
    .map_err(Error::Config)?;
```

### RUST-27: Make async errors `Send + Sync + 'static`

This lets them cross `.await` boundaries.

### RUST-28: Test error messages with `err.to_string()` when the error is not `PartialEq`

## Control flow

### RUST-3: Prefer combinators over manual matching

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

### RUST-14: Use `*_else` variants when the fallback allocates or calls a function

The plain variants evaluate the fallback even when it is not needed.

| Bad | Good |
| --- | --- |
| `unwrap_or(expensive_call())` | `unwrap_or_else(\|\| expensive_call())` |
| `ok_or(format!(...))` | `ok_or_else(\|\| format!(...))` |
| `map_or(String::new(), \|v\| ...)` | `map_or_else(\|e\| ..., \|v\| ...)` |

### RUST-10: Use `let ... else` for early returns

It keeps the happy path flat and readable. It discards the original error, so use `?` when the error should be propagated (see RUST-26).

```rust
let Ok(price) = parse_price(raw) else {
    return Err(Error::InvalidPrice);
};
```

### RUST-11: Use `if let ... else` when the else branch needs computation

```rust
if let Ok(price) = cache.get(pair) {
    publish(price);
} else {
    let price = compute_price(pair)?;
    cache.insert(pair, price);
    publish(price);
}
```

### RUST-12: Use `match` for inner patterns and nested results

Use it when matching on inner types, or when transforming `Result<T, E>` into `Result<Option<U>, E>`.

```rust
match fetch(id) {
    Ok(order) => Ok(Some(order.price)),
    Err(Error::NotFound) => Ok(None),
    Err(e) => Err(e),
}
```

## Iterators

### RUST-4: Prefer iterators for collection transforms

Use iterator chains rather than index loops. The compiler can fuse a chain into a single tight loop and avoid bounds checks. Iterators are lazy, so nothing runs until a consumer such as `.collect()`, `.sum()` or `.for_each()` is called.

### RUST-15: Prefer `for` for early exits and simple side effects

Use a `for` loop when the body needs `break`, `continue` or `return`, or only performs side effects.

### RUST-16: Do not collect into an intermediate `Vec`

Pass the iterator directly to the next step.

```rust
// bad
fn process(items: Vec<Item>) { ... }
process(orders.iter().map(to_item).collect());

// good
fn process(items: impl Iterator<Item = Item>) { ... }
process(orders.iter().map(to_item));
```

### RUST-17: Use `.sum()` instead of a summing `.fold()`

Do not write `.fold(0, |acc, x| acc + x)`.

### RUST-18: Prefer `.iter()` over `.into_iter()`

Use `.into_iter()` only when the collection needs to be consumed.

### RUST-19: Use `.enumerate()` instead of a manual counter

## Numbers

### RUST-29: Handle overflow explicitly

Where arithmetic can exceed its bounds, use `checked_*`, `saturating_*`, `wrapping_*` or `overflowing_*`. Never rely on the overflow panic, which only debug builds have by default.

### RUST-30: Never use `as` for narrowing casts

It silently truncates. Use `TryFrom` for narrowing, such as `u64::try_from(x)?`, and `From` for lossless widening.

### RUST-31: Never compare floats with `==`

Compare against a tolerance.

### RUST-32: Order and sort floats with `total_cmp`

### RUST-33: Forbid zero with `NonZero` types

Use `NonZeroUsize` and friends when zero is invalid. They also make `Option` free: `Option<NonZeroUsize>` is the size of a `usize`.

### RUST-34: Bound values with `.clamp(min, max)`

Use it instead of chaining `min` and `max`. It panics if `min > max`, so validate bounds that come from input or config.

## Async

### RUST-35: Never hold a `Mutex` or `RwLock` guard across an `.await`

Drop the guard first, or use `tokio::sync::Mutex` when the lock must span awaits.

### RUST-36: Run independent futures concurrently

Use `join!` or `try_join!` to wait for all of them, and `select!` to race them.

### RUST-37: Use only cancellation-safe futures in `select!` branches

Losing the race drops the future mid-flight, along with any data it has buffered.

### RUST-38: Use bounded channels

`mpsc::channel(n)` gives backpressure. An unbounded channel is an OOM waiting to happen.

### RUST-39: Choose the channel by communication pattern

| Pattern | Channel |
| --- | --- |
| Queue | `mpsc` |
| Request/response | `oneshot` |
| Pub-sub | `broadcast` |
| Latest value | `watch` |

### RUST-40: Manage dynamic sets of spawned tasks with `JoinSet`

### RUST-41: Shut down gracefully with `CancellationToken`

### RUST-42: Use native `async fn` in traits

It is stable since Rust 1.75. Use `#[async_trait]` only when `dyn` dispatch is needed.

Exception: `async fn` in a trait cannot promise a `Send` future, so in a public trait spell out the return type to satisfy RUST-43.

```rust
pub trait PriceSource {
    fn price(&self, pair: &Pair) -> impl Future<Output = Result<Price, Error>> + Send;
}
```

### RUST-43: Make public async types and futures `Send`

This lets them work with multi-threaded runtimes.

### RUST-44: Yield in CPU-heavy async loops

Add `yield_now().await` points to long-running loops that do heavy CPU work between awaits, so that other tasks are scheduled fairly. Loops that await Tokio's own channels, sockets or timers do not need it, because Tokio already makes those yield.

## Collections and allocation

### RUST-45: Pre-size collections

Use `Vec::with_capacity(n)` or `HashMap::with_capacity(n)` when the size is known or can be estimated.

### RUST-46: Reuse allocations

- Call `.clear()` on a buffer and reuse it across loop iterations.
- Use `x.clone_from(&src)` instead of `*x = src.clone()`.
- Use `drain(..)` to empty a collection while keeping its capacity.

### RUST-47: Avoid `format!` in hot paths

Use a string literal when the text is static, or `write!` into an existing buffer.

### RUST-48: Use the `Entry` API

It does one lookup instead of the two needed by `contains_key` followed by `insert`.

```rust
// bad
if !books.contains_key(&pair) {
    books.insert(pair, Book::new());
}

// good
books.entry(pair).or_insert_with(Book::new);
```

### RUST-49: Store frequently read immutable data as `Box<[T]>` or `Arc<str>`

Use these instead of `Vec<T>` or `String`, which carry spare capacity that is never used.

### RUST-50: Default to `Vec` for sequences

Use `VecDeque` for queues and deques. Avoid `LinkedList`.

### RUST-51: Choose the map by access pattern

| Need | Map |
| --- | --- |
| Fast, unordered access | `HashMap` |
| Sorted keys or range queries | `BTreeMap` |
| Insertion order | `IndexMap` (from the `indexmap` crate) |

### RUST-52: Use sets for membership tests and deduplication

Use `HashSet` or `BTreeSet`, not a linear `Vec::contains`.

### RUST-53: Use `BinaryHeap` for priority queues and repeated max extraction

## Clippy

### RUST-54: Always run clippy with warnings denied

```bash
cargo clippy --all-targets --all-features --locked -- -D warnings
```

This includes the `clippy::perf` lints, which warn by default. For performance feedback alone, run `cargo clippy -- -D clippy::perf`.

### RUST-55: Never silence warnings with `#[allow(...)]`

Use `#[expect(...)]` with a reason. It also warns once the suppression is no longer needed.

```rust
#[expect(clippy::large_enum_variant, reason = "short-lived, never stored in a collection")]
```

### RUST-56: Enforce the key lints

`needless_borrow`, `clone_on_copy` and `large_enum_variant` are on by default, so do not turn them off. The others are off by default, so RUST-54 only catches them once they are enabled in `Cargo.toml`:

```toml
[lints.clippy]
redundant_clone = "warn"
needless_collect = "warn"
map_unwrap_or = "warn"
```
