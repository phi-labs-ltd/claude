# Protobuf

## File structure

### PROTO-1: Name files `lower_snake_case.proto`

### PROTO-2: Match the directory to the package

`acme.user.v1` lives in `acme/user/v1/`, for example `acme/user/v1/user.proto`.

### PROTO-3: Keep files of the same package in the same directory

### PROTO-4: Keep files focused

Large files with many unrelated messages cause dependency bloat.

### PROTO-5: Limit line length

Keep lines to 80 characters where possible, and never over 120.

### PROTO-6: Indent with 2 spaces

### PROTO-7: Use `//` comments, not `/* */`

### PROTO-8: Order elements consistently

1. License header (if applicable)
2. File-level documentation (if applicable)
3. Syntax declaration
4. Package declaration
5. Imports
6. Options
7. Services (if any)
8. Messages, each entity immediately followed by its related Ref messages
9. Top-level enums (see PROTO-19 for when an enum may be nested)

This puts services, the primary API contract, first and keeps reference messages close to their entities.

## Package naming

### PROTO-9: Use dot-delimited lowercase names

Follow `company.product.domain.version`.

```proto
syntax = "proto3";

package acme.user.v1;
```

### PROTO-10: Always include a version suffix

For example `acme.user.v1` or `acme.billing.v2alpha1`.

### PROTO-11: Avoid language keywords in package names

They can break generated code. For example, `internal` blocks Go imports.

## Message design

### PROTO-12: Name messages in `PascalCase`

For example `UserProfile`, `OrderItem`.

### PROTO-13: Use singular nouns for non-repeated entities

### PROTO-14: Use specific message names

`CreateUserRequest`, not `Request`.

### PROTO-15: Treat abbreviations as single words

`GetDnsRequest`, not `GetDNSRequest`.

### PROTO-16: Name fields in `snake_case`

For example `user_id`, `created_at`.

### PROTO-17: Avoid abbreviations in field names

`message`, not `msg`.

### PROTO-18: Pluralize repeated fields

`repeated User users`.

### PROTO-19: Define messages and enums at the top level

Define messages and enums at the top level unless they are used exclusively by the parent, such as request-scoped types with no external meaning (`ListBooksRequest.OrderBy`).

## Field numbering

### PROTO-20: Pick field numbers by encoding cost

| Numbers | Use |
| --- | --- |
| 1-15 | Frequently set fields (1 byte tag) |
| 16-2047 | Standard fields (2 byte tag) |
| 19000-19999 | Never use, reserved by Protocol Buffers |
| 536870912 and up | Never use, above the maximum field number (536870911) |

### PROTO-21: Never reuse field numbers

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
