# BloodDB (Phase 1)

A small in-memory database written only in [Blood](https://github.com/anomalyco/blood).

## Rules

- Table names and column names are **case-sensitive** (for example, `students` and `Students` are different tables, and `name` and `Name` are different columns).
- Supported column types: `int` (`ColType.Int`) and `text` (`ColType.Text`).
- Phase 1 operations: `create_table`, `insert`, `select_all`, and `select_where`.
- Out of scope for Phase 1: delete, update, SQL parsing, persistence, indexes, and networking.

## Commands

Run these from inside `blooddb/`:

```powershell
# Type-check the project
blood check

# Run all tests
blood test

# Run the demo
blood run

# Build the binary
blood build
```

If `blood` is not on your `PATH`, invoke it using its full path (for example `%LOCALAPPDATA%\Programs\Blood\bin\blood.exe`).
