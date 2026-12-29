---
name: bolt-standards
description: Bolt's mandatory code conventions, per language (Rust, Protobuf, Solidity, Move), shared by all Bolt / Phi Labs repos. Use this skill whenever writing, editing, refactoring, or reviewing code in a Bolt repo, including any `.rs`, `.proto`, `.sol` or `.move` file, even if the user does not mention standards or style. Also use it when the user asks "what's our convention for X", mentions "bolt standards", or wants to add, change or remove a code convention.
---

# Bolt Standards

The single source of truth for code conventions across Bolt repos. The rules live in `references/`, one file per language, so only the relevant ones get loaded.

## Which files to read

Always read `references/general.md`, then the file for each language you are touching:

| Language | Files | Rules |
| --- | --- | --- |
| All | any | `references/general.md` |
| Rust | `.rs`, `Cargo.toml` | `references/rust.md` |
| Protobuf | `.proto`, `buf.yaml`, `buf.gen.yaml` | `references/protobuf.md` |
| Solidity | `.sol`, `foundry.toml` | `references/solidity.md` |
| Move | `.move`, `Move.toml` | `references/move.md` |

If a language is not listed, or its file has no rules yet, apply `general.md` and match the surrounding code. Do not present your own preferences as Bolt standards.

## Writing code

- Read the rules before writing, and check your diff against them before finishing.
- Apply them to code you add or change. Leave existing violations alone unless asked to fix them, and mention them if they matter; drive-by cleanups make diffs hard to review.
- A language rule beats a general rule when they conflict.
- These rules beat a repo's own `CLAUDE.md` and linter config, so that every repo stays consistent. When they conflict, follow the rule here and tell the user, so the repo gets fixed. Do not silence the linter or edit its config unless asked.

## Reviewing code

Report each violation with the file and line, the title of the rule it breaks, and the fix. Keep anything not backed by a written rule separate, labelled as a suggestion.

## Adding or changing a rule

Only add rules the user has asked for or approved, because every repo inherits them. Edit the files in the `phi-labs-ltd/claude` repo under `plugins/developer/skills/bolt-standards/`, not an installed copy of the plugin, which is overwritten on update.

1. Put the rule in the matching language file, or in `general.md` if it applies to every language. Check for an existing rule that already covers it or conflicts with it.
2. Use this format, dropping the example if the rule is obvious without one:

   ````markdown
   ### Short imperative title

   What to do, and why it matters. Any exceptions.

   ```rust
   // bad
   ...

   // good
   ...
   ```
   ````

3. For a new language, create `references/<language>.md`, add a row to the table above, and add the language to this skill's `description` so it triggers on those files.
4. Bump `version` in `plugins/developer/.claude-plugin/plugin.json`.

Leave out anything a formatter or linter already enforces; that belongs in its config.
