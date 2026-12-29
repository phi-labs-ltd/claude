# Protobuf

GEN-1 does not apply to Protobuf: comments are mandatory here (see PROTO-56). Most examples below omit them for brevity.

## File structure

### PROTO-1: Name files `lower_snake_case.proto`

### PROTO-2: Match the directory to the package

`acme.shop.user.v1` lives in `acme/shop/user/v1/`, for example `acme/shop/user/v1/user.proto`. This also keeps files of the same package in the same directory.

### PROTO-3: Keep files focused

Large files with many unrelated messages cause dependency bloat.

### PROTO-4: Limit line length

Keep lines to 80 characters where possible, and never over 120.

### PROTO-5: Indent with 2 spaces

### PROTO-6: Use `//` comments, not `/* */`

### PROTO-7: Order elements consistently

1. License header (if applicable)
2. File-level documentation (if applicable)
3. Syntax declaration
4. Package declaration
5. Imports
6. Options
7. Services (if any)
8. Messages, each entity immediately followed by its related reference (`Ref`) messages
9. Top-level enums (see PROTO-18 for when an enum may be nested)

This puts services, the primary API contract, first and keeps reference messages close to their entities.

## Package naming

### PROTO-8: Use dot-delimited lowercase names

Follow `company.product.domain.version`.

```proto
syntax = "proto3";

package acme.shop.user.v1;
```

### PROTO-9: Always include a version suffix

Pre-release versions count too, for example `acme.shop.billing.v2alpha1`.

### PROTO-10: Avoid language keywords in package names

They can break generated code. For example, `internal` blocks Go imports.

## Message design

### PROTO-11: Name messages in `PascalCase`

For example `UserProfile`, `OrderItem`.

### PROTO-12: Use singular nouns for non-repeated entities

### PROTO-13: Use specific message names

Use `CreateUserRequest`, not `Request`.

### PROTO-14: Treat abbreviations as single words

Use `GetDnsRequest`, not `GetDNSRequest`.

### PROTO-15: Name fields in `snake_case`

For example `user_id`, `created_at`.

### PROTO-16: Avoid abbreviations in field names

Use `message`, not `msg`.

### PROTO-17: Pluralize repeated fields

For example `repeated User users`.

### PROTO-18: Define messages and enums at the top level

Nest a type only when its parent is the sole user, such as a request-scoped type with no external meaning (`ListBooksRequest.OrderBy`).

## Field numbering

### PROTO-19: Pick field numbers by encoding cost

| Numbers | Use |
| --- | --- |
| 1-15 | Frequently set fields (1 byte tag) |
| 16-2047 | Standard fields (2 byte tag) |
| 19000-19999 | Never use, reserved by Protocol Buffers |
| 536870912 and up | Never use, above the maximum field number (536870911) |

### PROTO-20: Never reuse field numbers

Reusing a number corrupts data when decoding messages serialized with the old schema. Give each new field a number that has never been used.

## Field presence

### PROTO-21: Use `optional` when unset and empty mean different things

Implicit presence, the default for scalars, cannot distinguish an unset field from its zero value. Use `optional` when "not provided" differs from "provided as empty or zero". Message fields always have presence.

```proto
message Example {
  string name = 1;              // Implicit: "" means unset or empty
  optional string nickname = 2; // Explicit: can detect unset vs ""
  Address address = 3;          // Message: has presence
}
```

## Enums

### PROTO-22: Start enums with a zero value named `*_UNSPECIFIED`

Do not use `*_UNKNOWN` in new enums. Leave existing ones as they are, because renaming a value is a breaking change (see PROTO-41).

### PROTO-23: Give the zero value no semantic meaning

It only indicates "not set".

### PROTO-24: Prefix enum values with the enum name in `UPPER_SNAKE_CASE`

This avoids name collisions.

```proto
enum UserStatus {
  USER_STATUS_UNSPECIFIED = 0;
  USER_STATUS_ACTIVE = 1;
  USER_STATUS_INACTIVE = 2;
  USER_STATUS_SUSPENDED = 3;
}
```

### PROTO-25: Deprecate enum values, never remove them

```proto
enum Status {
  STATUS_UNSPECIFIED = 0;
  STATUS_ACTIVE = 1;
  STATUS_LEGACY = 2 [deprecated = true];
}
```

### PROTO-26: Do not use `allow_alias`

### PROTO-27: Put enum value comments above the value

Inline comments often do not appear in generated docs.

### PROTO-28: Do not share one comment across several enum values

A comment attaches only to the first value below it.

## Oneof

### PROTO-29: Use `oneof` when exactly one of several fields should be set

Model mutually exclusive states this way rather than as separate fields. It makes the API self-documenting and prevents invalid states at the schema level. Setting any member clears the others. A plain `oneof` also allows none to be set, so add `(buf.validate.oneof).required` to enforce exactly one. Readers cannot distinguish "not set" from "set to a field this version does not know".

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
    option (buf.validate.oneof).required = true;
    CreditCard credit_card = 1;
    BankAccount bank_account = 2;
    PayPalAccount paypal = 3;
  }
}
```

### PROTO-30: Evolve a `oneof` only by adding new fields

Moving existing fields into a `oneof`, or removing fields from one, is unsafe.

## Maps

### PROTO-31: Use only supported map types

Keys must be integral, `bool` or string types, not floats, bytes, enums or messages. Values can be any type except another map.

```proto
message Project {
  map<string, string> labels = 1;
  map<string, User> members = 2;
}
```

### PROTO-32: Do not rely on map iteration order

It is undefined.

## Well-known types

### PROTO-33: Prefer the standard `google.protobuf` types

| Type | Import | Use for |
| --- | --- | --- |
| `google.protobuf.Timestamp` | `google/protobuf/timestamp.proto` | Points in time |
| `google.protobuf.Duration` | `google/protobuf/duration.proto` | Time spans |
| `google.protobuf.FieldMask` | `google/protobuf/field_mask.proto` | Partial updates |
| `google.protobuf.Struct` | `google/protobuf/struct.proto` | Dynamic JSON-like data |
| `google.protobuf.Any` | `google/protobuf/any.proto` | Arbitrary message types |

### PROTO-34: Use a custom empty message, not `google.protobuf.Empty`

A custom message can gain fields later.

## Services and RPCs

### PROTO-35: Declare at most one service per file

### PROTO-36: Name services in `PascalCase`, typically with a `Service` suffix

### PROTO-37: Name RPCs with `PascalCase` verbs

For example `GetUser`, `CreateOrder`, `ListProducts`.

### PROTO-38: Use specific RPC names

Use `ActivateUser`, not `SetUserStatus`.

### PROTO-39: Name RPC messages `<Method>Request` and `<Method>Response`

### PROTO-40: Give each RPC its own request and response types

Never share them across RPCs, so that each can evolve independently.

```proto
service UserService {
  rpc GetUser(GetUserRequest) returns (GetUserResponse);
  rpc ListUsers(ListUsersRequest) returns (ListUsersResponse);
  rpc CreateUser(CreateUserRequest) returns (CreateUserResponse);
}
```

## Evolution

### PROTO-41: Never make a breaking change within a version

Avoid breaking changes like the plague: services running different schema versions stop working as expected. There are no exceptions.

Safe within a version:

- Add fields, enum values, messages, methods or services
- Mark elements `deprecated`

Never do these within a version, even though protobuf allows them on the wire, because they break generated code:

- Add `optional` to an existing scalar field
- Remove fields (PROTO-42) or enum values (PROTO-25)
- Convert between compatible types, such as `int32` to `int64` (PROTO-43)

Breaking on the wire or in JSON, so these always need a new version (see PROTO-44):

- Renumber fields
- Move fields into a `oneof` (PROTO-30)
- Change a field to an incompatible type (PROTO-43)
- Rename fields or enum values
- Change RPC signatures

### PROTO-42: Deprecate fields, never remove them

Keep deprecated fields indefinitely. Name the replacement in a comment.

```proto
message User {
  string id = 1;
  // Deprecated: Use display_name instead.
  string name = 2 [deprecated = true];
  string display_name = 3;
}
```

### PROTO-43: Never change a field's type in place

Within a version, add a new field and deprecate the old one. Otherwise, make the change in a new version (see PROTO-44).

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

### PROTO-44: Create a new version for any breaking change

Move from `v1` to `v2` for type changes, semantic changes or restructuring, even minimal ones. Versions are free, while keeping services compatible across a breaking change is a hassle and error-prone. Leave the old version working as it is.

### PROTO-45: Never use `reserved`

Reserving a field or enum value means removing it, which is a breaking change. Deprecate it instead. Leave any `reserved` statement that already exists in place, because deleting it would allow its numbers to be reused.

### PROTO-46: Check schema changes with `buf breaking`

Run it before finishing any `.proto` change:

```bash
buf breaking --against '.git#branch=main'
```

It cannot detect semantic changes, so check for those by reading the diff.

## API design

### PROTO-47: Use a field mask for partial updates

```proto
import "google/protobuf/field_mask.proto";

message UpdateUserRequest {
  User user = 1;
  google.protobuf.FieldMask update_mask = 2;
}
```

### PROTO-48: Use an enum instead of a boolean when the state might expand

A boolean cannot gain a third state without a new field.

```proto
// bad
message User {
  bool active = 1;
}

// good
message User {
  UserStatus status = 1; // The enum from PROTO-24
}
```

### PROTO-49: Paginate list RPCs with page tokens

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

### PROTO-50: Document implicit behaviour on the relevant field

Say so when an entity is auto-created, has reserved names, or has other special behaviour.

### PROTO-51: Use one form of each term everywhere

For example, always write "shortname", never "short name".

### PROTO-52: Leave no stale references

After renaming an entity or concept, update every comment that uses the old name.

### PROTO-53: Write comments as full sentences ending with a period

Watch for comments cut off mid-sentence, such as "typically by the" with nothing after it.

### PROTO-54: Use the correct article

Write "an Environment", not "a Environment", and "an Image", not "a Image".

### PROTO-55: Leave no typos

They are common in large proto changes, so run a spellcheck or read the comments carefully.

### PROTO-56: Comment every element

Every service, RPC, message, field, enum and enum value needs a comment. The schema is the API documentation, and its readers cannot see the code behind it.

### PROTO-57: Include an example value in field comments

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
  // This is the available balance as a decimal string, in tokens, not base units.
  // For example, it can be "1050.25".
  string balance = 1;
  // This is the unique account ID, which starts with "acc_".
  // For example, it can be "acc_7f3k9q2m".
  string id = 2;
}
```

## Other buf commands

```bash
buf lint        # Lint protos
buf format -w   # Format in place
buf generate    # Generate code
buf dep update  # Update dependencies
```
