<h1 align="center"><img src="assets/logo.png" alt="sangria" width="420"></h1>

Bloodletting for your disk: finds `node_modules` and Rust `target` directories in projects nobody
has touched for months, tells you how much space they take, and deletes them if you ask it to.

```
$ sangria ~/code
sangria: /home/me/code (report only, nothing is deleted)
8 projects, 8 dependency directories, 3 in projects idle for 180 days or more

   2.1 GB  rust  14 months    old-indexer/target
 310.4 MB  node    2 years    landing-page/node_modules
  54.7 MB  node    3 years  ! demo/node_modules

Reclaimable: 2.4 GB
! 1 without a lockfile: reinstalling may change versions.
Took 412ms: scanning 58ms, measuring 354ms
```

It is written in [Blood](https://github.com/anomalyco/blood), a pre-alpha language, partly as an
excuse to learn it. It works on macOS and Linux.

## Install

You need Blood 0.0.26 or later, and Clang 16 or later. Since Blood is still changing, a newer
version may need changes here.

```sh
git clone https://github.com/bilthon/sangria && cd sangria
blood test
blood build -o sangria
```

Then put the `sangria` binary somewhere on your `PATH`.

## Usage

```sh
sangria ~/code              # the 25 largest
sangria ~/code --all        # everything
sangria ~/code --days 365   # stricter: idle for a year
sangria ~/code --only rust --exclude work/big-project
sangria ~/code --delete     # lists everything, then asks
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

`blood test` runs the tests, most of them against an in-memory file system. The code that scans
cannot delete: only functions that declare `needs { Remover }` can.

## License

[MIT](LICENSE)
