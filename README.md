# sangria

Finds regenerable dependencies (`node_modules`, Rust `target`) in projects nobody has touched
for months, and tells you how much space they take. **This version only reports: it never deletes.**

```sh
blood build -o sangria
./sangria ~/Development            # the 25 largest
./sangria ~/Development --all      # everything
./sangria ~/Development --days 365 # stricter
```

While it works, one line on standard error shows how far it got and where it is. It is erased
before the report, and it is not drawn when standard error is not a terminal.

## Rules

- The unit is the project: the git repo or, without git, the directory with the outermost manifest.
- Its age is that of its newest file or last git ref movement, ignoring dependencies and caches.
- `node_modules` only counts next to a `package.json`, and `target` next to a `Cargo.toml`.
- If any part of a project could not be read, it is never treated as idle.
- `!` means there is no lockfile: reinstalling may change versions.
- Symlinks are never followed.

## Limits

- Sizes are estimates. On APFS, cloned files (pnpm and bun may use them) share space, so you
  could reclaim less than reported.
- `build`, `dist` and `vendor` are left alone because they can hold real code.

## Development

`blood test` runs the tests against an in-memory file system.
Tested with Blood 0.0.26.
