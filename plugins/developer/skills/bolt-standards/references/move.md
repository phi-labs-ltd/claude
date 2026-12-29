# Move

These rules target Sui Move. When the Sui documentation MCP server (https://sui.mcp.kapa.ai) is available, use it to verify details and to look up anything not covered here. It is an external service, so ask general questions and do not send it Bolt code.

## Patterns

### MOVE-1: Use the chain's established patterns

Use the ecosystem's established patterns for access control, capability passing and error codes rather than inventing a local scheme.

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
    app::create_item(b"sword".to_string(), scenario.ctx());

    scenario.next_tx(owner);
    let mut item = scenario.take_from_sender<Item>();
    app::set_name(&mut item, b"great sword".to_string());
    assert_eq!(app::name(&item), b"great sword".to_string());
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
    app::create_shared_item(b"shield".to_string(), scenario.ctx());

    scenario.next_tx(attacker);
    let mut item = scenario.take_shared<Item>();
    app::admin_update(&mut item, b"hacked".to_string(), scenario.ctx());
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
    app::increment(&mut counter);
    assert_eq!(app::value(&counter), 1);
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
