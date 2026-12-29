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
