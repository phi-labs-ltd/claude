# Protobuf

## File structure

### Name files `lower_snake_case.proto`

### Match the directory to the package

`acme.user.v1` lives in `acme/user/v1/`, for example `acme/user/v1/user.proto`. Files in the same package must be in the same directory.

### Keep files focused

Large files with many unrelated messages cause dependency bloat.

### Formatting

- Indent with 2 spaces.
- Keep lines to 80 characters where possible, and never over 120.
- Use `//` comments, not `/* */`.

### Order elements consistently

1. License header (if applicable)
2. File-level documentation (if applicable)
3. Syntax declaration
4. Package declaration
5. Imports
6. Options
7. Services (if any)
8. Messages, each entity immediately followed by its related Ref messages
9. Enums, standalone and not nested in messages

This puts services, the primary API contract, first and keeps reference messages close to their entities.

## Package naming

### Use dot-delimited lowercase names

Follow `company.product.domain.version`.

```proto
syntax = "proto3";

package acme.user.v1;
```

### Always include a version suffix

For example `acme.user.v1` or `acme.billing.v2alpha1`.

### Avoid language keywords in package names

They can break generated code. For example, `internal` blocks Go imports.
