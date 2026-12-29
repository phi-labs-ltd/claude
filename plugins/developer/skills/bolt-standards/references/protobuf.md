# Protobuf

GEN-1 does not apply to Protobuf: comments are mandatory here (see PROTO-58). Most examples below omit them for brevity.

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
8. Messages, each entity immediately followed by its related reference (`Ref`) messages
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

Use `CreateUserRequest`, not `Request`.

### PROTO-15: Treat abbreviations as single words

Use `GetDnsRequest`, not `GetDNSRequest`.

### PROTO-16: Name fields in `snake_case`

For example `user_id`, `created_at`.

### PROTO-17: Avoid abbreviations in field names

Use `message`, not `msg`.

### PROTO-18: Pluralize repeated fields

For example `repeated User users`.

### PROTO-19: Define messages and enums at the top level

Nest a type only when its parent is the sole user, such as a request-scoped type with no external meaning (`ListBooksRequest.OrderBy`).

## Field numbering

### PROTO-20: Pick field numbers by encoding cost

| Numbers | Use |
| --- | --- |
| 1-15 | Frequently set fields (1 byte tag) |
| 16-2047 | Standard fields (2 byte tag) |
| 19000-19999 | Never use, reserved by Protocol Buffers |
| 536870912 and up | Never use, above the maximum field number (536870911) |

### PROTO-21: Never reuse field numbers

Reusing a number corrupts data when decoding messages serialized with the old schema. Deprecated fields stay in the message and keep their number (see PROTO-43), so give a new field a number that has never been used.

## Field presence

### PROTO-22: Use `optional` when unset and empty mean different things

Implicit presence, the default for scalars, cannot distinguish an unset field from its zero value. Use `optional` when "not provided" differs from "provided as empty or zero". Message fields always have presence.

```proto
message Example {
  string name = 1;              // Implicit: "" means unset or empty
  optional string nickname = 2; // Explicit: can detect unset vs ""
  Address address = 3;          // Message: has presence
}
```

## Enums

### PROTO-23: Start enums with a zero value named `*_UNSPECIFIED`

Do not use `*_UNKNOWN` in new enums. Leave existing ones as they are, because renaming a value is a breaking change (see PROTO-42).

### PROTO-24: Give the zero value no semantic meaning

It only indicates "not set".

### PROTO-25: Prefix enum values with the enum name in `UPPER_SNAKE_CASE`

This avoids name collisions.

```proto
enum UserStatus {
  USER_STATUS_UNSPECIFIED = 0;
  USER_STATUS_ACTIVE = 1;
  USER_STATUS_INACTIVE = 2;
  USER_STATUS_SUSPENDED = 3;
}
```

### PROTO-26: Deprecate enum values, never remove them

```proto
enum Status {
  STATUS_UNSPECIFIED = 0;
  STATUS_ACTIVE = 1;
  STATUS_LEGACY = 2 [deprecated = true];
}
```

### PROTO-27: Do not use `allow_alias`

### PROTO-28: Put enum value comments above the value

Inline comments often do not appear in generated docs.

### PROTO-29: Do not share one comment across several enum values

A comment attaches only to the first value below it.

## Oneof

### PROTO-30: Use `oneof` when exactly one of several fields should be set

Model mutually exclusive states this way rather than as separate fields. It makes the API self-documenting and prevents invalid states at the schema level. Setting any member clears the others. Readers cannot distinguish "not set" from "set to a field this version does not know".

```proto
message SearchQuery {
  oneof query {
    option (buf.validate.oneof).required = true;
    string text = 1;
    int64 id = 2;
    EmailFilter email = 3;
  }
}

message PaymentMethod {
  oneof method {
    CreditCard credit_card = 1;
    BankAccount bank_account = 2;
    PayPalAccount paypal = 3;
  }
}
```

### PROTO-31: Evolve a `oneof` only by adding new fields

Moving existing fields into a `oneof`, or removing fields from one, is unsafe.

## Maps

### PROTO-32: Use only supported map types

Keys must be integral or string types, not floats, bytes, enums or messages. Values can be any type except another map.

```proto
message Project {
  map<string, string> labels = 1;
  map<string, User> members = 2;
}
```

### PROTO-33: Do not rely on map iteration order

It is undefined.

## Well-known types

### PROTO-34: Prefer the standard `google.protobuf` types

| Type | Import | Use for |
| --- | --- | --- |
| `google.protobuf.Timestamp` | `google/protobuf/timestamp.proto` | Points in time |
| `google.protobuf.Duration` | `google/protobuf/duration.proto` | Time spans |
| `google.protobuf.FieldMask` | `google/protobuf/field_mask.proto` | Partial updates |
| `google.protobuf.Struct` | `google/protobuf/struct.proto` | Dynamic JSON-like data |
| `google.protobuf.Any` | `google/protobuf/any.proto` | Arbitrary message types |

### PROTO-35: Use a custom empty message, not `google.protobuf.Empty`

A custom message can gain fields later.

## Services and RPCs

### PROTO-36: Declare at most one service per file

### PROTO-37: Name services in `PascalCase`, typically with a `Service` suffix

### PROTO-38: Name RPCs with `PascalCase` verbs

For example `GetUser`, `CreateOrder`, `ListProducts`.

### PROTO-39: Use specific RPC names

Use `ActivateUser`, not `SetUserStatus`.

### PROTO-40: Name RPC messages `<Method>Request` and `<Method>Response`

### PROTO-41: Give each RPC its own request and response types

Never share them across RPCs, so that each can evolve independently.

```proto
service UserService {
  rpc GetUser(GetUserRequest) returns (GetUserResponse);
  rpc ListUsers(ListUsersRequest) returns (ListUsersResponse);
  rpc CreateUser(CreateUserRequest) returns (CreateUserResponse);
}
```

## Evolution

### PROTO-42: Never make a breaking change within a version

Avoid breaking changes like the plague: services running different schema versions stop working as expected. There are no exceptions.

Safe within a version:

- Add fields, enum values, messages, methods or services
- Mark elements `deprecated`

Never do these within a version, even though protobuf allows them on the wire, because they break generated code:

- Add `optional` to an existing scalar field
- Remove fields or enum values, with or without `reserved`
- Move fields into a `oneof`
- Convert between compatible types (`int32` to `int64`)

Breaking on the wire or in JSON, so these always need a new version (see PROTO-45):

- Renumber fields
- Change a field to an incompatible type
- Rename fields or enum values
- Change RPC signatures

### PROTO-43: Deprecate fields, never remove them

Keep deprecated fields indefinitely. Name the replacement in a comment.

```proto
message User {
  string id = 1;
  // Deprecated: Use display_name instead.
  string name = 2 [deprecated = true];
  string display_name = 3;
}
```

### PROTO-44: Never change a field's type in place

Within a version, add a new field and deprecate the old one. Otherwise, make the change in a new version (see PROTO-45).

```proto
message User {
  // Deprecated: Use user_role instead.
  string role = 3 [deprecated = true];
  UserRole user_role = 4;
}

enum UserRole {
  USER_ROLE_UNSPECIFIED = 0;
  USER_ROLE_ADMIN = 1;
  USER_ROLE_MEMBER = 2;
}
```

### PROTO-45: Create a new version for any breaking change

Move from `v1` to `v2` for type changes, semantic changes or restructuring, even minimal ones. Versions are free, while keeping services compatible across a breaking change is a hassle and error-prone. Leave the old version working as it is.

### PROTO-46: Never use `reserved`

Reserving a field or enum value means removing it, which is a breaking change. Deprecate it instead. Leave any `reserved` statement that already exists in place, because deleting it would allow its numbers to be reused.

### PROTO-47: Check schema changes with `buf breaking`

Run it before finishing any `.proto` change:

```bash
buf breaking --against '.git#branch=main'
```

It cannot detect semantic changes, so check for those by reading the diff.

## API design

### PROTO-48: Use a field mask for partial updates

```proto
import "google/protobuf/field_mask.proto";

message UpdateUserRequest {
  User user = 1;
  google.protobuf.FieldMask update_mask = 2;
}
```

### PROTO-49: Use an enum instead of a boolean when the state might expand

A boolean cannot gain a third state without a new field.

```proto
// bad
message User {
  bool active = 1;
}

// good
message User {
  UserStatus status = 1;
}

enum UserStatus {
  USER_STATUS_UNSPECIFIED = 0;
  USER_STATUS_ACTIVE = 1;
  USER_STATUS_INACTIVE = 2;
  USER_STATUS_SUSPENDED = 3;
}
```

### PROTO-50: Paginate list RPCs with page tokens

```proto
message ListUsersRequest {
  int32 page_size = 1;
  string page_token = 2;
}

message ListUsersResponse {
  repeated User users = 1;
  string next_page_token = 2;
}
```

## Documentation

Documentation errors erode trust in the API and confuse implementers. Check these on every comment you write or review.

### PROTO-51: Document implicit behaviour on the relevant field

Say so when an entity is auto-created, has reserved names, or has other special behaviour.

### PROTO-52: Use one form of each term everywhere

For example, always write "shortname", never "short name".

### PROTO-53: Leave no stale references

After renaming an entity or concept, update every comment that uses the old name.

### PROTO-54: Write comments as full sentences ending with a period

### PROTO-55: Leave no truncated comments

Watch for comments cut off mid-sentence, such as "typically by the" with nothing after it.

### PROTO-56: Use the correct article

Write "an Environment", not "a Environment", and "an Image", not "a Image".

### PROTO-57: Leave no typos

They are common in large proto changes, so run a spellcheck or read the comments carefully.

### PROTO-58: Comment every element

Every service, RPC, message, field, enum and enum value needs a comment. The schema is the API documentation, and its readers cannot see the code behind it.

### PROTO-59: Include an example value in field comments

The type alone rarely shows the expected format: a `string` may hold a decimal, or an ID with a specific structure. State the format and give a realistic example. Message fields need no example, since their own fields carry them.

```proto
// bad
message Account {
  // The balance.
  string balance = 1;
  // The ID.
  string id = 2;
}

// good
message Account {
  // Available balance as a decimal string, in whole tokens.
  // Example: "1050.25".
  string balance = 1;
  // Unique account ID, prefixed with "acc_".
  // Example: "acc_7f3k9q2m".
  string id = 2;
}
```

## Buf commands

```bash
buf lint                                   # Lint protos
buf format -w                              # Format in place
buf breaking --against '.git#branch=main'  # Check for breaking changes
buf generate                               # Generate code
buf dep update                             # Update dependencies
```
