# Solidity

GEN-1 does not apply to NatSpec on `external` and `public` functions. It still applies to every other comment.

## Patterns

### SOL-1: Use the chain's established patterns

Use the ecosystem's established patterns for access control and error handling rather than inventing a local scheme.

### SOL-2: Choose the deployment pattern by use case

Prefer the least complex one that fits.

| Pattern | Use case | Complexity |
| --- | --- | --- |
| Factory | Multiple instances | Low |
| Clone (ERC-1167) | Gas-efficient copies | Medium |
| UUPS | Upgradeable contracts | Medium |
| Diamond (ERC-2535) | Unlimited contract size | High |

## Security

### SOL-3: Follow checks-effects-interactions

Apply this order in every function that changes state:

1. Checks: validate inputs, permissions and balances.
2. Effects: update the contract's own state.
3. Interactions: call other contracts or transfer funds.

Changing state after an external call allows reentrancy, because the callee can call back in before the state is updated.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract SecureVault {
    mapping(address => uint256) public balances;

    error InsufficientBalance();
    error TransferFailed();

    function withdraw(uint256 amount) external {
        if (balances[msg.sender] < amount) revert InsufficientBalance();

        balances[msg.sender] -= amount;

        (bool ok,) = msg.sender.call{value: amount}("");
        if (!ok) revert TransferFailed();
    }
}
```

### SOL-4: Restrict privileged functions with access modifiers

Without one, anyone can call the function. This includes `_authorizeUpgrade` in UUPS contracts.

### SOL-7: Add `nonReentrant` to functions that make external calls

Use OpenZeppelin's `ReentrancyGuard` in addition to SOL-3, not instead of it. Checks-effects-interactions in one function does not stop the callee from entering another function that shares the same state, so guard those functions too.

The guard only covers its own contract and does not protect `view` functions, which other contracts may read mid-update.

```solidity
function withdraw(uint256 amount) external nonReentrant { ... }
function transferBalance(address to, uint256 amount) external nonReentrant { ... }
```

## Compiler limits

### SOL-5: Fix "stack too deep" with structs or helper functions

The EVM can only reach 16 stack slots, so group related variables into a struct or move logic into helpers.

### SOL-6: Split contracts that exceed 24 KB into libraries

Use `external` or `public` library functions, because `internal` ones are inlined into the contract and do not reduce its size.
