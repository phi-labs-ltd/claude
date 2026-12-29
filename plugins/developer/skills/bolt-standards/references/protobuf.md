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
9. Top-level enums (see [Nesting](#nesting) for when an enum may be nested)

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

## Message design

### Name messages in `PascalCase`

- Use singular nouns for non-repeated entities: `UserProfile`, `OrderItem`.
- Be specific: `CreateUserRequest`, not `Request`.
- Treat abbreviations as single words: `GetDnsRequest`, not `GetDNSRequest`.

### Name fields in `snake_case`

- For example `user_id`, `created_at`.
- Avoid abbreviations: `message`, not `msg`.
- Pluralize repeated fields: `repeated User users`.

### Nesting

Define messages and enums at the top level unless they are used exclusively by the parent, such as request-scoped types with no external meaning (`ListBooksRequest.OrderBy`).

## Field numbering

### Pick field numbers by encoding cost

| Numbers | Use |
| --- | --- |
| 1-15 | Frequently set fields (1 byte tag) |
| 16-2047 | Standard fields (2 byte tag) |
| 19000-19999 | Never use, reserved by Protocol Buffers |
| 536870912 and up | Never use, above the maximum field number (536870911) |

### Never reuse field numbers

When removing a field, reserve both its number and its name. Reusing a number corrupts data when decoding messages serialized with the old schema.

```proto
message User {
  reserved 4, 8 to 10;
  reserved "legacy_field", "old_status";

  string id = 1;
  string email = 2;
  string name = 3;
  string display_name = 5;
}
```
