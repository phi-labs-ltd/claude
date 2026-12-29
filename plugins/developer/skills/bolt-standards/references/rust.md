# Rust

### Convert types with standard traits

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

### No module-level doc comments

Do not write `//!` comments.

### Prefer combinators and iterators over manual plumbing

Use `?`, `map`, `and_then`, `ok_or` and `unwrap_or_default` where they read better than a `match` or `if let` chain, and iterator adaptors where they are clearer than index loops.

### Implement `Default` for default values

Use `impl Default` (or derive it), not a constructor such as `fn empty()`.

### Do not clone to dodge the borrow checker

Restructure ownership or borrow instead of adding a `clone()` just to make it compile.
