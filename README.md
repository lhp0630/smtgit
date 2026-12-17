# smtgit

**smtgit finds Git repositories by nesting depth and runs `git sync --prune` on them in batches.**

Use it when a directory contains multiple repositories, or when a repository contains nested repositories or submodules. Instead of recursively pulling every repository it encounters, smtgit lets you control how deeply it searches.

## Why smtgit?

- **Update a collection of repositories:** Sync repositories stored under a common directory.
- **Include nested repositories when needed:** Choose whether to update only the first level or all nested repositories and submodules.
- **Keep the search scope predictable:** Set the Git-repository nesting depth instead of relying on ordinary directory depth.

## Features

- Finds Git worktree roots, including submodules.
- Scans for nested Git repositories.
- Controls discovery depth with `--sdepth`.
- Continues after an individual sync fails and reports the batch result.
- Uses Bash and the system Git installation; no additional runtime dependencies.

## Requirements

- Bash 4.3 or later.
- Git.

## Quick Start

Clone the project:

```bash
git clone https://github.com/lhp0630/smtgit.git
cd smtgit
```

Show command help:

```bash
bash smtgit.sh help
bash smtgit.sh help sync
```

Pull the first-level repositories under a directory:

```bash
bash smtgit.sh sync -p "$HOME/projects"
```

Replace `$HOME/projects` with the directory that contains your repositories.

## How It Works

`sdepth` is the number of nested Git worktree levels to discover. It is **not** the number of filesystem directory levels. Ordinary directories do not consume a level.

For example, a repository nested inside another repository is one additional Git-repository level, regardless of how many ordinary directories separate them.

| Target passed with `-p` | `--sdepth 1` (default) | `--sdepth 0` |
|---|---|---|
| A Git worktree root | Pull that repository only. | Pull it, then discover and pull nested repositories. |
| A directory that is not a Git worktree root | Discover and pull first-level repositories below it. | Discover and sync repositories at all nested levels. |

## Usage

```bash
bash smtgit.sh sync -p <path> [--sdepth <0|1>]
```

| Option | Description |
|---|---|
| `-p`, `--path` | Target directory. Required. Accepts an absolute path, relative path, or `.`. |
| `--sdepth 1` | Discover first-level nested repositories. This is the default. |
| `--sdepth 0` | Discover repositories at all nested levels. |
| `-h`, `--help` | Show command help. |

Examples:

```bash
# Pull first-level repositories under a directory
bash smtgit.sh sync -p /path/to/projects

# Explicitly set the default discovery depth
bash smtgit.sh sync -p /path/to/projects --sdepth 1

# Pull the current repository only
bash smtgit.sh sync -p .

# Pull the current repository and all nested repositories
bash smtgit.sh sync -p . --sdepth 0
```

See [docs/sync.md](docs/sync.md) for complete command behavior, discovery rules, and exit codes.

## Safety and Limitations

- smtgit runs `git pull --prune` in each discovered repository. It does not run `reset` or `clean`.
- smtgit passes `--prune` to `git pull`; merge, rebase, and fast-forward behavior follows each repository's Git configuration. Merge, rebase, and fast-forward behavior follows each repository's Git configuration.
- A failed sync does not stop the batch. smtgit processes the remaining repositories and exits with status `1` if any sync fails.
- Hidden directories are not scanned, so repositories inside directories whose names begin with `.` are not discovered.
- The current CLI accepts only `--sdepth 0` and `--sdepth 1`.

## Documentation

- [Sync command reference](docs/sync.md)
- [Contributor and agent guidance](AGENTS.md)

## License

This repository does not currently include a `LICENSE` file. No license is declared; do not assume that the project is distributed under an open-source license.
