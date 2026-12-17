# Sync repositories

Use `sync` to find Git repositories under a target directory and run `git sync --prune` in each one.

## Requirements

- Bash 4.3 or later
- Git available on `PATH`

## Command

```bash
bash smtgit.sh sync --path <directory> [--sdepth <0|1>]
```

| Option | Required | Default | Description |
|---|---:|---:|---|
| `-p`, `--path` | Yes | — | Directory to process. Accepts an absolute path, relative path, or `.`. |
| `--sdepth` | No | `1` | How many levels of nested Git repositories to discover. Only `0` and `1` are currently supported. |
| `-h`, `--help` | No | — | Show help for the `sync` command. |

## Choose a search depth

`sdepth` counts nested Git repositories, not ordinary directories. Moving through normal directories does not increase the depth.

- `--sdepth 1` (default): Find repositories at the first nesting level. Do not search inside those repositories for more repositories.
- `--sdepth 0`: Find repositories at every nesting level.

For a directory that is not itself a Git repository:

```text
projects/
├── app-one/              # Git repository: found at level 1
│   └── vendor/
│       └── library/      # Git repository: found only with sdepth 0
└── app-two/              # Git repository: found at level 1
```

## What happens to the target path?

| Target passed with `--path` | `--sdepth 1` (default) | `--sdepth 0` |
|---|---|---|
| A Git repository root | Sync that repository only. | Pull it and all nested repositories. |
| A directory that is not a Git repository root | Find and sync first-level repositories below it. | Find and sync repositories at all nested levels. |

A path inside a repository is not treated as the repository root. The target must be the worktree root for the first row to apply.

## Examples

Sync first-level repositories under a directory:

```bash
bash smtgit.sh sync -p "$HOME/projects"
```

The following command is equivalent because depth `1` is the default:

```bash
bash smtgit.sh sync -p "$HOME/projects" --sdepth 1
```

Sync the current repository only:

```bash
bash smtgit.sh sync -p .
```

Sync the current repository and all nested repositories, including submodules:

```bash
bash smtgit.sh sync -p . --sdepth 0
```

Show help:

```bash
bash smtgit.sh help
bash smtgit.sh help sync
# Or:
bash smtgit.sh sync --help
```

## Pull behavior and limitations

- smtgit runs `git sync --prune` in each discovered repository with `--prune` enabled. Merge, rebase, and fast-forward behavior follows that repository's Git configuration.
- A failed sync does not stop the batch. smtgit continues with the remaining repositories and reports the number of successful and failed syncs.
- Directories whose names begin with a dot are not scanned. Repositories inside hidden directories are therefore not discovered.
- The target must exist and be a directory.
- If no repositories are found, smtgit prints a warning and exits successfully.

## Exit status

| Status | Meaning |
|---:|---|
| `0` | All syncs succeeded, no repositories were found, or help was requested. |
| `1` | Invalid arguments, an invalid target path, or at least one failed sync. |
