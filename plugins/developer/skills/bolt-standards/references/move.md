# Move

These rules target Sui Move. When the Sui documentation MCP server (https://sui.mcp.kapa.ai) is available, use it to verify details and to look up anything not covered here. It is an external service, so ask general questions and do not send it Bolt code.

## Patterns

### MOVE-1: Use the chain's established patterns

Use the ecosystem's established patterns for access control, capability passing and error codes rather than inventing a local scheme.

## Functions

### MOVE-26: Never use `public entry`

Make a function `public`, so other modules and PTBs can compose it, or `entry`, for a transaction endpoint only.

Use `entry` only for convenience endpoints that are intentionally not composable, such as a wrapper that calls a `public` function and transfers the result to the sender. Exception: a function that takes `Random` must be `entry`, because the compiler rejects it as `public`.

```move
// bad
public entry fun do_something() { }

// good
public fun mint(ctx: &mut TxContext): NFT { }
entry fun mint_and_keep(ctx: &mut TxContext) { }
```

### MOVE-27: Return objects instead of transferring them internally

A `public` function returns its result, so the caller in a PTB decides what to do with it. If a convenience endpoint is needed, add a separate `entry` wrapper.

```move
// bad
public fun mint_and_transfer(ctx: &mut TxContext) {
    let nft = NFT { id: object::new(ctx) };
    transfer::transfer(nft, ctx.sender());
}

// good
public fun mint(ctx: &mut TxContext): NFT {
    NFT { id: object::new(ctx) }
}

entry fun mint_and_keep(ctx: &mut TxContext) {
    let nft = mint(ctx);
    transfer::transfer(nft, ctx.sender());
}
```

### MOVE-28: Order parameters consistently

1. Objects, starting with the primary object being acted on
2. Capabilities, such as `AdminCap`
3. Primitive values, such as amounts, flags and addresses
4. `Clock`, the exception to objects coming first
5. `ctx: &mut TxContext`, always last

```move
// bad
public fun authorize_action(
    cap: &AdminCap,
    value: u8,
    clock: &Clock,
    app: &mut App,
    ctx: &mut TxContext,
) { }

// good
public fun authorize_action(
    app: &mut App,
    cap: &AdminCap,
    value: u8,
    clock: &Clock,
    ctx: &mut TxContext,
) { }
```

## Naming

This module follows all the naming rules below:

```move
module my_pkg::game;

use std::string::String;

const MAX_LEVEL: u64 = 100;

#[error]
const ENotAuthorized: vector<u8> = b"Caller is not authorized";
#[error]
const EMaxLevelReached: vector<u8> = b"Player is already at max level";

public struct AdminCap has key { id: UID }

public struct Player has key, store { id: UID, username: String, xp: u64, level: u64 }

public struct InventoryKey(String) has copy, drop, store;

public struct XpEarned has copy, drop { player: ID, amount: u64 }
public struct LeveledUp has copy, drop { player: ID, new_level: u64 }

public fun username(p: &Player): String { p.username }
public fun xp(p: &Player): u64 { p.xp }
public fun level(p: &Player): u64 { p.level }
public fun xp_mut(p: &mut Player): &mut u64 { &mut p.xp }
```

### MOVE-29: Name error constants `E` plus PascalCase

| Bad | Good |
| --- | --- |
| `NOT_AUTHORIZED` | `ENotAuthorized` |
| `INSUFFICIENT_LIQUIDITY` | `EInsufficientLiquidity` |
| `ROLE_MISSING` | `ERoleMissing` |

### MOVE-30: Give errors a message with `#[error]`

Default to an `#[error]` constant of type `vector<u8>`. If a message is not wanted, use `const EName: u64 = 0;`.

### MOVE-31: Name getters after the field

Do not use a `get_` prefix. Append `_mut` to a mutable getter.

| Bad | Good |
| --- | --- |
| `get_xp()` | `xp()` |
| `get_role_admin()` | `role_admin()` |
| `get_xp_mut()` | `xp_mut()` |

### MOVE-32: Name regular constants in `ALL_CAPS`

Use `FEE_NUMERATOR`, not `feeNumerator`.

### MOVE-33: End capability names with `Cap`

Objects that are not capabilities stay plain nouns, such as `Pool`, `RoleRegistry` or `AccessControl`.

| Bad | Good |
| --- | --- |
| `Admin` | `AdminCap` |
| `GameAdmin` | `GameAdminCap` |
| `MintAuthority` | `MintCap` |

### MOVE-34: Name events in the past tense

| Bad | Good |
| --- | --- |
| `CreatePool` | `PoolCreated` |
| `AddLiquidity` | `LiquidityAdded` |
| `RemoveLiquidity` | `LiquidityRemoved` |
| `Swap` | `Swapped` |
| `EarnXp` | `XpEarned` |
| `LevelUp` | `LeveledUp` |
| `GrantRole` | `RoleGranted` |
| `RevokeRole` | `RoleRevoked` |

### MOVE-35: Do not put `Potato` in hot potato names

Use `FlashLoanReceipt`, not `FlashLoanPotato`, and `Promise`, not `PromisePotato`.

### MOVE-36: Use positional structs with a `Key` suffix as dynamic field keys

Give them `copy, drop, store`.

```move
// bad
public struct ItemSlot has copy, drop, store { name: String }

// good
public struct ItemKey(String) has copy, drop, store;
public struct ConfigKey() has copy, drop, store;
```

## Object design

### MOVE-12: Do not add `store` to objects that need custom transfer rules

Once an object has `store`, any module can call `public_transfer` on it, which bypasses your enforcement logic permanently. This includes admin capabilities: give `AdminCap` only `key`, so that only its own module can transfer it.

### MOVE-13: Do not use `VecMap` for large collections

It has O(n) lookup and is stored inline, so it quickly hits the 256 KB object size limit. Use `Table` or another collection backed by dynamic fields.

### MOVE-14: Choose the dynamic field type by what it holds

Use `dynamic_object_field` when the child must stay queryable by ID in explorers. Use `dynamic_field` for plain values.

### MOVE-15: Remove dynamic fields before deleting their parent object

Any field left behind becomes permanently inaccessible.

### MOVE-16: Prefer immutable references on shared objects

Take `&T` rather than `&mut T` where possible, to maximize parallel execution.

## Display

### MOVE-17: Use `sui::display_registry`, not `sui::display`

`sui::display` is the legacy V1 module. Existing V1 displays were moved to Display V2 by a system snapshot migration.

### MOVE-18: Share the display after setting its fields

Call `display_registry::share(display)`. A display that is not shared cannot be discovered.

## Syntax

These rules assume the 2024 edition.

### MOVE-19: Use method syntax

```move
// bad
tx_context::sender(ctx);
object::delete(id);
let value = coin::value(&payment);
let balance = coin::into_balance(payment);
balance::join(&mut pool.reserve, balance);
let coin = coin::from_balance(balance::split(&mut pool.reserve, amount), ctx);

// good
ctx.sender();
id.delete();
let value = payment.value();
let balance = payment.into_balance();
pool.reserve.join(balance);
let coin = coin::from_balance(pool.reserve.split(amount), ctx);
```

Chain calls where it stays readable:

```move
let balance = payment.split(amount, ctx).into_balance();
```

### MOVE-20: Use vector literals

```move
// bad
let mut v = vector::empty();
vector::push_back(&mut v, 10);

// good
let mut v = vector[10];
```

### MOVE-21: Use index syntax for collections

```move
// bad
let first = vector::borrow(&v, 0);
let val = vec_map::get(&map, &key);

// good
let first = &v[0];
let val = &map[&key];
```

### MOVE-22: Use quoted string literals

Do not use `string::utf8()` or convert a byte string. The expected type decides between `String` and `ascii::String`, so annotate it when it cannot be inferred. Otherwise the literal defaults to `vector<u8>` with a warning.

```move
// bad
let s = string::utf8(b"hello");
let s = "hello";

// good
let s: String = "hello";
let ascii: std::ascii::String = "hello";
fun name(): String { "hello" }
```

Convert explicitly when the bytes are not known at compile time:

```move
let s = bytes.to_string();
let ascii = bytes.to_ascii_string();
```

### MOVE-23: Use option macros

Do not pair `is_some` with `destroy_some`.

```move
// bad
if (opt.is_some()) {
    let value = opt.destroy_some();
    call_function(value);
};
let value = if (opt.is_some()) { opt.destroy_some() } else { default };

// good
opt.do!(|value| call_function(value));
let value = opt.destroy_or!(default);
```

### MOVE-24: Use loop macros instead of manual counters

| Task | Macro |
| --- | --- |
| Repeat, or iterate from 0 to n - 1 | `n.do!(\|i\| ...)` |
| Visit each element by reference | `vec.do_ref!(\|e\| ...)` |
| Build a vector from a range | `vector::tabulate!(n, \|i\| ...)` |
| Reduce to one value | `vec.fold!(init, \|acc, e\| ...)` |
| Keep matching elements (requires `T: drop`) | `vec.filter!(\|e\| ...)` |

```move
// bad
let mut i = 0;
while (i < vec.length()) {
    call_function(&vec[i]);
    i = i + 1;
};

// good
vec.do_ref!(|e| call_function(e));

32u8.do!(|_| do_action());
let squares = vector::tabulate!(5, |i| i * i);
let sum = source.fold!(0, |acc, v| acc + v);
let filtered = source.filter!(|e| e > 10);
```

### MOVE-25: Ignore unused fields with `..` when destructuring

```move
// bad
let MyStruct { id, field_1: _, field_2: _, field_3: _ } = value;

// good
let MyStruct { id, .. } = value;
```

## Test style

### MOVE-2: Do not prefix tests with `test_` in `_tests` modules

The module name already says they are tests. Use descriptive names that read as statements, such as `owner_can_update_item`.

### MOVE-3: Compare with `assert_eq!`, not `assert!`

`assert_eq!` shows both values on failure. Use plain `assert!` only for boolean conditions with nothing to compare.

```move
use std::unit_test::assert_eq;

// bad
assert!(result == 100);

// good
assert_eq!(result, 100);
assert!(is_valid);
assert!(vec.length() > 0);
```

### MOVE-4: Do not pass abort codes to `assert!` in tests

A numeric code can match an application error code by accident and confuse debugging.

```move
// bad
assert!(balance > 0, 1);

// good
assert!(balance > 0);
```

### MOVE-5: Clean up test objects with `std::unit_test::destroy`

Do not use `sui::test_utils::destroy`, which is deprecated, or custom functions such as `nft.destroy_for_testing()`.

```move
use std::unit_test::destroy;

destroy(nft);
destroy(app);
```

## Expected failures

### MOVE-6: Merge `#[test]` and `#[expected_failure]` on one line

```move
// bad
#[test]
#[expected_failure(abort_code = my_package::app::EInvalidInput)]
fun invalid_input_aborts() { /* ... */ }

// good
#[test, expected_failure(abort_code = my_package::app::EInvalidInput)]
fun invalid_input_aborts() { /* ... */ }
```

### MOVE-7: Tie `abort_code` to the module that aborts

Reference the constant from the aborting module, and the compiler infers `location` from it.

Set `location` explicitly when `abort_code` is a number or a constant mirrored in the test module. A mirrored constant otherwise defaults to the test module, and a number matches an abort from any module.

```move
// In my_package::app_tests, where the abort happens in my_package::app
const ENotAuthorized: u64 = 0;

// bad: location defaults to app_tests
#[test, expected_failure(abort_code = ENotAuthorized)]
fun unauthorized_call_aborts() { /* ... */ }

// good: location is inferred as app
#[test, expected_failure(abort_code = my_package::app::ENotAuthorized)]
fun unauthorized_call_aborts() { /* ... */ }
```

`location` takes a fully qualified module path (`my_package::app`), a bare name when a `use my_package::app;` alias is in scope, or `Self` for the current module.

### MOVE-8: Skip cleanup in `expected_failure` tests

Code after the expected abort never runs, so do not call `.end()` or destroy objects there. End the test with a bare `abort`, which lets it leave values without `drop` unconsumed.

```move
// bad
#[test, expected_failure(abort_code = my_app::EInsufficientBalance)]
fun withdraw_more_than_balance_aborts() {
    let mut scenario = test_scenario::begin(@0xA);
    let coin = my_app::withdraw(1000, scenario.ctx());
    destroy(coin);
    scenario.end();
}

// good
#[test, expected_failure(abort_code = my_app::EInsufficientBalance)]
fun withdraw_more_than_balance_aborts() {
    let mut scenario = test_scenario::begin(@0xA);
    let _coin = my_app::withdraw(1000, scenario.ctx());
    abort
}
```

## Test context

### MOVE-9: Use `tx_context::dummy()` for simple tests

It is enough for pure functions, single operations, and anything that only needs a context to create objects.

```move
// bad
#[test]
fun mint_returns_correct_value() {
    let mut scenario = test_scenario::begin(@0xA);
    let item = app::create_item(100, scenario.ctx());
    assert_eq!(item.value(), 100);
    destroy(item);
    scenario.end();
}

// good
#[test]
fun mint_returns_correct_value() {
    let ctx = &mut tx_context::dummy();
    let item = app::create_item(100, ctx);
    assert_eq!(item.value(), 100);
    destroy(item);
}
```

### MOVE-10: Use `test_scenario` for multi-transaction and authorization tests

Use it for multiple transactions or senders, shared objects, transfers between addresses, `init` functions, and epoch or time manipulation.

| Function | Purpose |
| --- | --- |
| `test_scenario::begin(@addr)` | Start a scenario with `@addr` as the first sender |
| `scenario.next_tx(@addr)` | Advance to a new transaction with `@addr` as sender |
| `scenario.take_from_sender<T>()` | Take an owned object sent to the current sender |
| `scenario.return_to_sender(obj)` | Return an owned object to the current sender |
| `scenario.take_shared<T>()` | Take a shared object by type |
| `test_scenario::return_shared(obj)` | Return a shared object |
| `scenario.has_most_recent_for_sender<T>()` | Check whether the sender has an object of type `T` |
| `scenario.end()` | Finalize the scenario, required in tests that do not abort |

Owned object, updated by its owner in a second transaction:

```move
#[test]
fun owner_can_update_item() {
    let owner = @0xA;
    let mut scenario = test_scenario::begin(owner);
    app::create_item("sword", scenario.ctx());

    scenario.next_tx(owner);
    let mut item = scenario.take_from_sender<Item>();
    item.set_name("great sword");
    assert_eq!(item.name(), "great sword");
    scenario.return_to_sender(item);

    scenario.end();
}
```

Unauthorized caller:

```move
#[test, expected_failure(abort_code = app::ENotOwner)]
fun non_owner_cannot_update_item() {
    let owner = @0xA;
    let attacker = @0xB;
    let mut scenario = test_scenario::begin(owner);
    app::create_shared_item("shield", scenario.ctx());

    scenario.next_tx(attacker);
    let mut item = scenario.take_shared<Item>();
    item.admin_update("hacked", scenario.ctx());
    abort
}
```

Shared object:

```move
#[test]
fun shared_counter_increments() {
    let mut scenario = test_scenario::begin(@0xA);
    app::create_counter(scenario.ctx());

    scenario.next_tx(@0xB);
    let mut counter = scenario.take_shared<Counter>();
    counter.increment();
    assert_eq!(counter.value(), 1);
    test_scenario::return_shared(counter);

    scenario.end();
}
```

### MOVE-11: Test `init` through a `#[test_only]` wrapper

`test_scenario::begin` does not run `init`, and tests cannot call it directly. Expose a helper such as `init_for_testing` from the module.

```move
// In my_package::app
#[test_only]
public fun init_for_testing(ctx: &mut TxContext) {
    init(ctx);
}

// In my_package::app_tests
#[test]
fun init_creates_admin_cap() {
    let mut scenario = test_scenario::begin(@0xA);
    app::init_for_testing(scenario.ctx());

    scenario.next_tx(@0xA);
    assert!(scenario.has_most_recent_for_sender<AdminCap>());

    scenario.end();
}
```
