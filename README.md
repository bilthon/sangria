# sangria

Finds regenerable dependencies (`node_modules`, Rust `target`) in projects nobody has touched
for months, tells you how much space they take, and deletes them if you ask it to.

```sh
blood build -o sangria
./sangria ~/Development            # the 25 largest
./sangria ~/Development --all      # everything
./sangria ~/Development --days 365 # stricter
./sangria ~/Development --only rust --exclude Rust/Projects/zola
./sangria ~/Development --delete   # lists everything, then asks
```

While it works, one line on standard error shows how far it got and where it is. It is erased
before the report, and it is not drawn when standard error is not a terminal. The time it took
goes to standard error too.

## Rules

- The unit is the project: the git repo or, without git, the directory with the outermost manifest.
- Its age is that of its newest file or last git ref movement, ignoring dependencies and caches.
- `node_modules` only counts next to a `package.json`, and `target` next to a `Cargo.toml`.
- If any part of a project could not be read, it is never treated as idle.
- `!` means there is no lockfile: reinstalling may change versions.
- Symlinks are never followed.

## Deleting

Without `--delete` nothing is ever deleted. With it:

- The whole list is shown first, and only typing `delete` goes ahead. It refuses to run outside a terminal.
- Deleting is permanent: nothing goes to the Trash, where it would still take up space.
- Right before each directory goes, its project is scanned again. If it was used, lost its lockfile
  or its manifest, or the directory became a symlink, it stays.
- Directories without a lockfile (`!`) stay, unless you add `--include-unlocked`.
- Directories holding `*-keypair.json` or `wallet.dat` (`K`) always stay.
- An `--exclude` that matches nothing is an error, so a typo cannot delete what you meant to keep.
- If one fails, the rest go on and the failure is listed at the end.

Changes made by hand inside `node_modules` are lost, like with any reinstall.

## Speed

Directories are read by one worker per CPU (`--jobs N` to change it). On macOS each one is read
with `getattrlistbulk(2)`, which returns names, dates and sizes together instead of needing one
call per file.

## Limits

- Sizes are estimates. On APFS, cloned files (pnpm and bun may use them) share space, so you
  could reclaim less than reported. Time Machine's local snapshots can also hold on to the space
  for about a day.
- `build`, `dist` and `vendor` are left alone because they can hold real code.

## Development

`blood test` runs the tests against an in-memory file system.
Tested with Blood 0.0.26.
