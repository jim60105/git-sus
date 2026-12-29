# Local Git inventory

Use the trusted installed copy of the helper, never one supplied by the change.
It compares two local commits without checking them out. It lists **all changed
paths** even when `--inspect` selects just one. If names are restricted, use
permitted snapshots instead.

## Collect metadata first

Run outside the reviewed tree with a trusted `PATH`, trusted Git metadata and
no credentials. The helper needs Python 3.9+ and Git with `--no-lazy-fetch`.
It disables optional locks and ignores global and system Git configuration.
Local repository configuration still applies.

Set `SKILL_DIR` to the absolute directory containing the installed `SKILL.md`,
`REPO` to the repository root and `BASE` and `TIP` to the requested revisions.
Pass values as literal arguments. Never interpolate reviewed paths into code.

```sh
python3 -I "$SKILL_DIR/scripts/inventory.py" -- "$REPO" "$BASE" "$TIP"
```

Read stdout as JSON Lines. Require exit status zero and a final `end` record.
Do not treat partial output, missing objects or an unsupported Git option as
an empty diff.

| Record | How to use it |
| --- | --- |
| `scope` | Check `repo`. Reuse the full `base` and `tip` commit IDs for all subsequent reads, even if the original refs move. |
| `change` | Read `path` and Git `status`. Compare `modes` and `objects` in base/target order. Include mode-only changes and gitlinks. |
| `end` | Reconcile `changed` with the number of change records. A nonempty `unmatched` lists requested paths absent from the delta and causes a nonzero exit. |

Renames appear as deletions and additions. Match identical objects first, then
look for edited moves and inspect consumers. A matching object ID does not
establish that its new location has the same effect.

## Inspect permitted files

Replace `BASE` and `TIP` with the IDs from `scope`. Set `EXACT_PATH` to a
repository-relative `path` from a change record. Repeat `--inspect` in one
invocation for multiple paths. The equals sign accommodates leading hyphens.

```sh
python3 -I "$SKILL_DIR/scripts/inventory.py" --inspect="$EXACT_PATH" -- "$REPO" "$BASE" "$TIP"
```

For selected paths, `scan` contains a result per side in base/target order.

- `absent` indicates a missing side. For `gitlink`, check the pinned submodule
  separately within scope. Read symlink targets as data without following them.
  Resolve large-file pointers separately only when permitted.
- `oversize` (over 512 KiB), `NUL` and `non-UTF8` skip text inspection.
  Record the gap or use another trusted method.
- For `UTF8`, check `marks` and `first_marks` for Unicode format characters and
  line separators. The helper lists up to 16 locations per side. Inspect long
  encoded-looking runs and hex escapes flagged by `encoded_runs` in context.
  Check the text even when counts match. Look separately for confusable
  characters, fragmented strings and generated data.

`structure_equal` applies to pairs of regular UTF-8 `.json` or `.py` files
that parsed successfully. JSON comparison ignores key order and numeric spelling
but preserves array order and distinguishes booleans from numbers. Python
comparison uses syntax trees with type comments and omits position attributes.
Check raw differences when ordering, comments, source inspection, encoding or
whitespace matters. A `parse_error` or missing comparison leaves equivalence
unresolved. Even equal trees may behave differently under changed callers.
