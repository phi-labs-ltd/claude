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

## Errors and control flow

### RUST-13: Never use `unwrap()` or `expect()` in production code

Reserve them for tests and provably impossible cases.

### RUST-3: Prefer combinators over manual matching

Use `?`, `map`, `and_then` and `unwrap_or_default` where they read better than a `match` or `if let` chain. Convert between `Option` and `Result` with `.ok()`, `.ok_or()` and `.ok_or_else()`, never with a `match`.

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

It keeps the happy path flat and readable. It discards the original error, so use `?` when the error should be propagated.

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
