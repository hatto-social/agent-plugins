---
name: hatto-card
description: Use when making, extending, validating, exporting, or inspecting Hatto or Anki decks with the hatto-card CLI.
---

# hatto-card

Use this skill to build or check a Hatto deck with the Rust CLI `hatto-card` from [hatto-social/hatto](https://github.com/hatto-social/hatto) `packages/hatto_card`. The tool writes a provisional deck JSON file, appends notes, validates that file, exports an `.apkg` for one deck and its subdecks, and inspects an existing apkg through Stage E. It does not open a user collection. Collections it creates are temporary directories.

Flags and commands below are the ones `hatto-card --help` prints on current `main` (`c185328`, which contains the audited tree `2fe3e6e` plus the `cargo build-cli` alias). Do not invent subcommands. There is no `doctor` subcommand and no `install` subcommand.

## Check the binary before use

A stale `hatto-card` already on `PATH` (for example an old `~/.cargo/bin/hatto-card`) can shadow the binary you just built. Before any other command:

```sh
command -v hatto-card
hatto-card --help
```

Help must list `new`, `validate`, `export`, `add-note`, `add-notes`, and `inspect`. If it does not, do not use that binary. Call the `target/release/hatto-card` you built, by path, until `command -v hatto-card` prints that path.

`hatto-card` is built from the hatto repository. The repository documents this and nothing else:

1. Rust 1.97.1 (`rust-toolchain.toml`) and `protoc` 31.1 on `PATH` as `protoc`.
2. The Anki submodule present: `git clone --recursive https://github.com/hatto-social/hatto.git`, or `git submodule update --init --recursive` inside an existing clone.
3. From the repository root:

```sh
cargo build-cli
```

That alias is `build --release --locked -p hatto_card --bin hatto-card`. It writes `target/release/hatto-card`. Flutter is not required. The command does not copy the binary onto `PATH`.

## Invocation

```text
hatto-card [--json] <command> [flags]
hatto-card [--json] <command> --help
```

Put a plain `--json` before the command. It prints one JSON object on stdout. `--json=true` is not the json flag. `--` is not an end-of-flags marker; the CLI rejects it as an unexpected argument.

`-h`, `--help`, and the bare word `help` print help on stdout and exit 0, for the top level and for each command (`hatto-card new --help`, and the same for `validate`, `export`, `add-note`, `add-notes`, and `inspect`). A token is help or `--json` only when it is not the value of a flag. `--field --json` and `--tag --help` are field or tag text.

`--flag=value` is the same as `--flag value` for flags that take a value. A value may start with `-` or `--`. `--empty` takes no value; `--empty=true` is an error.

Exit codes:

| Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Validation or I/O failure |
| 2 | Usage error (missing command, unknown command, missing or repeated flag, bad number) |

Check the exit code first. With `--json`, both success and failure are one JSON object on stdout, and failure currently has two shapes (see below). Without `--json`, success is pretty-printed JSON on stdout and failures are text on stderr.

## Commands

### new

```text
hatto-card [--json] new [--empty] [--output FILE] [--deck-name NAME]
    [--notetype NAME]
```

| Flag | Meaning |
| --- | --- |
| `--output FILE` | Write the deck JSON here. Omit it to print the deck and write no file. |
| `--deck-name NAME` | `deck_name`. Default `Example`. Empty is rejected. |
| `--notetype NAME` | Seed notetype, stock or Hatto spelling. |
| `--empty` | Write `notes: []` instead of the 3 example notes. |

Every run mints a new UUIDv4 `job_id` and `op_id`. Without `--empty` the deck has three notes and, if `--notetype` is omitted, `notetype` stays `Basic`. `--empty` without `--notetype` writes `notetype` `Hatto Basic`. With `--output`, `media/dot.png` is created beside the file when that file is missing. An existing `dot.png` is left unchanged. `validate` and `export` still reject a deck whose `notes` array is empty.

Success JSON: `{"ok": true, "deck": <deck object>}`.

### validate

```text
hatto-card [--json] validate --deck FILE
hatto-card [--json] validate --deck -
```

`--deck FILE` is the deck JSON. `--deck -` reads the deck JSON from stdin and resolves a relative `media_dir` from the current directory. The command checks the deck and does not write an apkg.

Success JSON: `{"ok": true, "notes": [{"location", "guid"}, ...]}`.

### export

```text
hatto-card [--json] export --deck FILE --output FILE
hatto-card [--json] export --deck - --output FILE
```

| Flag | Meaning |
| --- | --- |
| `--deck FILE` | Deck JSON, or `-` to read stdin. |
| `--output FILE` | Apkg to write. |

The package is the root `deck_name` and every note deck under it (`Root::Sub`). `--deck -` resolves a relative `media_dir` from the current directory. Export runs the same checks as `validate`, builds a temporary collection, and writes the apkg. It does not open a user collection.

Success JSON: `{"ok": true, "apkg", "deck_id", "notes": [{"location", "guid"}, ...]}`.

### add-note

```text
hatto-card [--json] add-note --deck FILE --notetype NAME --field TEXT
    [--field TEXT ...] [--tag TEXT ...] [--deck-name NAME] [--output FILE]
    [--op-id UUID] [--k N]
hatto-card [--json] add-note --deck FILE --notetype NAME --field TEXT
    [--field TEXT ...] [--job-id UUID] --source-guid TEXT
```

| Flag | Meaning |
| --- | --- |
| `--deck FILE` | Deck JSON to update. |
| `--output FILE` | Write this path instead of `--deck`. |
| `--notetype NAME` | Must be the same notetype as the deck (`Basic` and `Hatto Basic` match). The note does not store a notetype. |
| `--deck-name NAME` | This note's deck: the root, or `root::child` with no empty segment. |
| `--field TEXT` | One field, repeatable, in notetype order. At least one is required. |
| `--tag TEXT` | Tag, repeatable. Omitted from the note when absent. The value may start with `-`. |
| `--op-id UUID` | Local note `op_id`. Default is a new UUIDv4. |
| `--k N` | Local note index (`u32`). Requires `--op-id`. |
| `--job-id UUID` | Stored on an imported note. Not used to derive the guid. |
| `--source-guid TEXT` | Imported note source bytes. Not trimmed. |

`--job-id` and `--source-guid` cannot be combined with `--op-id` or `--k`. With no guid flags, `add-note` makes a UUIDv4 `op_id` and sets `k` to 0, so the guid changes on every run. `--k` without `--op-id` is `OP_ID_REQUIRED`. The file is written only after the same checks as `validate`. A failure leaves the deck file unchanged.

Success JSON: `{"ok": true, "path", "notes", ...}` plus `op_id` and `k` for a local note, or `job_id` and `source_guid` for an imported note.

### add-notes

```text
hatto-card [--json] add-notes --deck FILE --input FILE|-
    [--output FILE] [--op-id UUID] [--start-k N] [--notetype NAME]
```

| Flag | Meaning |
| --- | --- |
| `--deck FILE` | Deck JSON to update. |
| `--input FILE` | A JSON array, JSONL (one object per line, blank lines skipped), or `-` for stdin. |
| `--output FILE` | Write this path instead of `--deck`. |
| `--notetype NAME` | Default seed notetype for items that omit it. |
| `--op-id UUID` | `op_id` for items that omit local and import ids. One new UUIDv4 when the flag is omitted. |
| `--start-k N` | First `k` for those items. Default 0. Must be a `u32`. |

Each object has `fields` (required, non-empty) and may set `tags`, `notetype`, `deck_name`, `op_id` and `k`, or `job_id` and `source_guid`. Any other key is `UNKNOWN_FIELD`. An object that sets none of `op_id`, `k`, and `source_guid` uses this command's `--op-id` and `k` starting at `--start-k`, increasing by 1. An object with `k` and no `op_id` uses `--op-id` and is rejected when that flag is omitted. An object may name a seed notetype that differs from the deck; that name is stored on the note. `add-note` does not allow that. Failures for notes added by this call are located at `input[N]`, not at the index in the whole deck. The file is written only after every note passes the same checks as `validate`. A failure leaves the deck file unchanged.

Success JSON: `{"ok": true, "path", "added", "notes"}`. When any item used the command `op_id`, the object also has `op_id`. When any item took an automatic `k`, it also has `start_k`.

### inspect

```text
hatto-card [--json] inspect FILE
```

`FILE` is a positional path and must not start with `-`. The file is only read. inspect copies it into a new temporary data directory and reads it with Stage E. It does not call resident lookup or import finish, and it does not open a user collection. The temporary directory is removed before exit, including on failure.

Default output is pretty-printed JSON. `--json` prints the same object on one line. Notes stay in note-id order. Each note has `guid`, `content_hash` (lowercase hex of the 32-byte hash), `notetype_id`, and `mod` (Anki's note mod).

Size limits, the v0 desktop ceilings:

| Limit | Value |
| --- | --- |
| Compressed package | 512 MiB (`512 * 1024 * 1024` bytes) |
| Uncompressed zip entry sum | 2 GiB (`2 * 1024 * 1024 * 1024` bytes) |

A missing path, a file that is not an apkg, or a package over a limit exits non-zero.

Success JSON: `{"ok": true, "notes": [{"guid", "content_hash", "notetype_id", "mod"}, ...]}`.

## Deck file

No separate contract document defines this file. The shape is the thinnest map onto Anki and can change.

| Field | Meaning |
| --- | --- |
| `deck_name` | Deck created on export. |
| `job_id` | Accepted and ignored. A note may still set its own. Neither derives a guid. |
| `op_id` | UUID for local notes. A note may override it. |
| `notetype` | Stock notetype name or its Hatto name. Default `Basic` when absent. |
| `media_dir` | Files added on export. Relative to the deck file, or to the current directory when the deck is read from stdin. |
| `notes[].source_guid` | Imported note. Guid is `normalize_import_guid(source_guid)`. |
| `notes[].k` | Local note. Guid is `local_note_guid(op_id, k)`, a UUIDv5 of `note:{k}` in the `op_id` namespace. |
| `notes[].fields` | Field strings, one per notetype field, in notetype order. |
| `notes[].tags` | Tag list. |
| `notes[].notetype` | Optional. Overrides the deck notetype for this note. |
| `notes[].deck_name` | Optional. The deck `deck_name`, or `{deck_name}::...` with no empty segment. |

A note sets `source_guid` or `k`, not both. `source_guid` is not trimmed, case-folded, or Unicode-normalized. An empty `source_guid` is `GUID_FORMAT`. The same derived guid twice in the file is `NOTE_GUID_DUPLICATE`.

`notetype_legacy` is rejected with `NOTETYPE_LEGACY` before the other checks. Any value is rejected, including `null` and an object whose `id` is 0. `Image Occlusion` and any name not in the table below is `NOTETYPE_UNKNOWN`.

## Notetypes

Either spelling is accepted. The apkg carries the Hatto name and the fixed id.

| `deck.json` `notetype` | Name in the apkg | Id |
| --- | --- | --- |
| `Basic` or `Hatto Basic` | `Hatto Basic` | 1767225600001 |
| `Basic (and reversed card)` or `Hatto Basic (and reversed card)` | `Hatto Basic (and reversed card)` | 1767225600002 |
| `Basic (optional reversed card)` or `Hatto Basic (optional reversed card)` | `Hatto Basic (optional reversed card)` | 1767225600003 |
| `Basic (type in the answer)` or `Hatto Basic (type in the answer)` | `Hatto Basic (type in the answer)` | 1767225600004 |
| `Cloze` or `Hatto Cloze` | `Hatto Cloze` | 1767225600005 |

Pass one `--field` per field of that notetype, in order. The CLI returns `FIELD_COUNT` when the count does not match the seed notetype. Do not guess the count. The Basic examples in the hatto-card README use two fields. A Cloze note's first field must contain `{{cN::...}}` with `N` >= 1 (`CLOZE_MISSING` otherwise).

Local `<img src>` and `[sound:...]` names must be files in `media_dir`. `http://`, `https://`, and `data:` are skipped. A missing local file is `MEDIA_MISSING`.

Do not rebuild the seed package inside the hatto repository. Export depends on its notetype ids.

## Error codes

| Code | When |
| --- | --- |
| `GUID_FORMAT` | A guid string is not a lowercase hyphenated UUID version 4 or 5, or `source_guid` is empty. |
| `NOTE_GUID_DUPLICATE` | The same derived guid appears twice in this file. |
| `NOTETYPE_LEGACY` | The deck sets `notetype_legacy`. |
| `NOTETYPE_UNKNOWN` | A deck or note notetype is not a seed name. The message lists the allowed names. |
| `FIELD_COUNT` | A note's field count is not the notetype's field count. |
| `CLOZE_MISSING` | A Cloze note's first field has no `{{cN::...}}` deletion. |
| `MEDIA_MISSING` | A local media reference is not a file in `media_dir`. |
| `DECK_NAME_INVALID` | A note deck name is empty, has an empty segment, or is outside the root. |
| `OP_ID_REQUIRED` | `add-note --k` or a batch item `k` is set without an `op_id`. |
| `UNKNOWN_FIELD` | A batch note object has a key other than `fields`, `tags`, `notetype`, `deck_name`, `op_id`, `k`, `job_id`, or `source_guid`. |

## Rules you must follow

- Set `--op-id` and `--k` explicitly on `add-note`. On `add-notes`, set `--op-id` and either `--start-k` or a `k` on each object. A local note's guid is derived only from `op_id` and `k`. Omitting them mints a new `op_id` and uses `k` 0, so the guid changes on every run. `op_id` must be unique per deck: do not reuse one deck's `op_id` on another deck. Inside one deck, each local note needs a distinct `k` for that `op_id`.
- Pass large field values via stdin. Do not put them in argv. Use `add-notes --input -` (JSON array or JSONL) or `--input FILE`. Use `validate --deck -` and `export --deck -` when the deck JSON itself is large. Relative `media_dir` is then resolved from the current directory.
- Leave more than 1 second between exports of the same deck. Note `mod` is unix seconds. A second export in that same second keeps `mod`. A content change with equal `mod` classifies as `LOCAL_NEWER`, not `CHANGED`.
- A media-only change re-imports as `SAME`, not updated. The note content hash is the fields and tags. Media bytes are not an input, so replacing a media file without editing fields or tags does not change the hash, and equal hashes classify as `SAME`.
- A tag-only change counts as `CHANGED` once the new export's `mod` is greater than the resident note's `mod`. Tags are part of the content hash. That is why the one-second wait above matters: the same tag edit exported in the same unix second is `LOCAL_NEWER`.
- Never point `export --output` at the input `deck.json`. Export reads the deck first, then writes the apkg to `--output`. If that path is the deck file, the apkg overwrites `deck.json` and the command still exits 0.
- Writes are not atomic. Deck JSON is written in place, and the apkg is written in place to `--output`. A crash can leave a partial file. A failed check does not write: `add-note` and `add-notes` leave the existing deck unchanged when validation fails. That is not an atomic replace of a successful write.
- Error JSON currently has two shapes, so check the exit code first. With `--json`, stdout is one object either way:
  - `{"ok": false, "errors": [], "message": "<text>"}` for usage (exit 2) and for I/O or other single-message failures (exit 1).
  - `{"ok": false, "errors": [{"location", "message", "code"?}, ...]}` for deck problems (exit 1). There is no top-level `message`. `code` is omitted when the problem has an empty code.
  Exit 0 is `{"ok": true, ...}`. Do not decide success from which keys are present.

## Example

```sh
hatto-card --json new --empty --output deck.json --deck-name "My deck" --notetype "Hatto Basic"
hatto-card --json add-note --deck deck.json --notetype "Hatto Basic" \
  --field "front" --field "back" --op-id "$OP_ID" --k 0
hatto-card --json add-notes --deck deck.json --input - --op-id "$OP_ID" --start-k 1 <<'EOF'
{"fields":["second front","second back"],"tags":["example"]}
EOF
hatto-card --json validate --deck deck.json
hatto-card --json export --deck deck.json --output out.apkg
hatto-card --json inspect out.apkg
```

Use a new UUIDv4 for `$OP_ID` for this deck, and keep that same value for later notes. `--output out.apkg` must be a different path from `deck.json`. Wait more than one second before exporting this deck again.
