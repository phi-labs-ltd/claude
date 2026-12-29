# Rust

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

### RUST-2: No module-level doc comments

Do not write `//!` comments.

### RUST-3: Prefer combinators over manual matching

Use `?`, `map`, `and_then`, `ok_or` and `unwrap_or_default` where they read better than a `match` or `if let` chain.

### RUST-4: Prefer iterator adaptors over index loops

Use them where they are clearer than the loop.

### RUST-5: Implement `Default` for default values

Use `impl Default` (or derive it), not a constructor such as `fn empty()`.

### RUST-6: Do not clone to dodge the borrow checker

Restructure ownership or borrow instead of adding a `clone()` just to make it compile.
