# BloodDB

A small in-memory database written only in [Blood](https://github.com/anomalyco/blood), with a WebAssembly browser playground in `web/`.

## Rules

- Table names and column names are **case-sensitive** (for example, `students` and `Students` are different tables, and `name` and `Name` are different columns).
- Supported column types: `int` (`ColType.Int`) and `text` (`ColType.Text`).
- Column constraints: `primary_key` (implies `not_null` and `unique`; at most one per table), `unique` (allows multiple `null` values), and `not_null`.
- **`null` semantics:**
  - Filtering by `null` means **`IS NULL`** in `select_where`, `update_where`, and `delete_where`.
  - An empty string `""` (`Value.Text { value: "" }`) and `null` (`Value.Null`) are distinct values.
- **Atomicity:** Any failed `create_table`, `insert`, `update_where`, or `delete_where` leaves the database unchanged — including a multi-row `update_where` that hits a constraint violation on one of the matching rows.
- `update_where` and `delete_where` with zero matching rows return `0` and change nothing.
- Out of scope: SQL parsing, persistence, Firebase, charts, indexes, and networking.

## Commands

Run these from inside `blooddb/`:

```powershell
# Type-check the workspace
blood check

# Run all tests
blood test

# Run the CLI demo
blood run

# Build the WebAssembly playground
cd web
blood build --target wasm32-unknown-unknown --emit cdylib -o blooddb.wasm
```

If `blood` is not on your `PATH`, invoke it using its full path (for example `%LOCALAPPDATA%\Programs\Blood\bin\blood.exe`).
