# Working with Git LFS

This guide explains how to set up Git LFS, download and upload large files, and fix common problems.

Git LFS is useful for repositories with images, snapshot tests, design assets, or binary frameworks. It keeps the Git history small, so cloning and fetching stay fast.

## Before you start

Please consider the following:

- Git stores only a small pointer file. The real content lives on the LFS server.
- `git fetch` downloads commits. Use `git lfs fetch` to download LFS content explicitly.
- `git lfs push` uploads LFS content only. It does not push commits.

## How it works

When you add a tracked file, Git LFS stores its content in `.git/lfs/objects`. Git commits only the pointer, which records the object ID and file size. When you push, the `pre-push` hook uploads new objects before the commits reach the remote.

When you check out a branch, the smudge filter reads each pointer and restores the real file. If the object is not cached locally, Git LFS downloads it first. A file that opens as a few lines of text is usually a pointer that was never downloaded.

The file patterns tracked by LFS are listed in `.gitattributes`. Commit this file so that everyone on the team uses the same rules.

## Setting up a development environment

### Setup Git LFS

Install Git LFS with [Homebrew](https://brew.sh/), then run inside the repository:

```bash
brew install git-lfs
git lfs install
git lfs pull
```

This will:

- Install the Git LFS command-line tool.
- Set up the LFS filters and hooks. (Pass `--local` to `git lfs install` to apply filters only to the current repository instead of your global config.)
- Download the LFS files for your current branch.

### Skipping downloads

To check out a branch without downloading LFS files, run:

```bash
GIT_LFS_SKIP_SMUDGE=1 git checkout develop
```

To make this the default, run:

```bash
git lfs install --skip-smudge
```

To undo it, run:

```bash
git lfs install --force
```

### Downloading files

To download the files for one branch and then place them in your working tree:

```bash
git lfs fetch origin develop
git lfs checkout
```

To download files for the entire repository history:

```bash
git lfs fetch --all origin
```

Replace `origin` with `upstream` to fetch from the other remote.

### Uploading files

Upload LFS objects for a specific branch:

```bash
git lfs push origin develop
```

When moving all LFS files from `upstream` to `origin`:

```bash
git lfs fetch --all upstream
git lfs push --all origin
```

> [!WARNING]
> Fetching the whole history can take a long time and use a lot of disk space. Check your free space before you start. Git commits and tags must still be pushed separately.

## Troubleshooting

Start by reading the full error message. It usually shows whether the problem is authentication, a missing object, or the network. Then run `git lfs env` to confirm which server and settings are in use.

### Missing objects

Find the commits that added or removed a pointer:

```bash
git log --all -S "f71157a2b3031ff4ba712e4437b1764d191b37949b31057f73d7d72d07f45b19" --oneline --stat
```

Then:

1. Fetch from every remote:
   ```bash
   git lfs fetch --all origin
   git lfs fetch --all upstream
   ```
2. Ask teammates whether they still have the file locally.
3. Once you have it, push all objects and verify in a fresh clone:
   ```bash
   git lfs push --all origin
   ```
4. If no server, clone, or backup has the file, you need to recreate it and commit it again.

> [!NOTE]
> A recreated file gets the same object ID only if its content matches byte for byte. Otherwise, old commits will still point to the missing object.

### Temporary workarounds

Use these only while fixing a problem:

```bash
git config lfs.allowincompletepush true
git config lfs.skipdownloaderrors true
git config lfs.fetchexclude "*__Snapshots__*,*.png"
git config lfs.sshtransfer never
```

This will:

- Let a push continue with missing objects, so others may get broken pointers.
- Let checkout continue after failed downloads, leaving pointer files.
- Skip snapshots and every PNG, so snapshot tests may fail.
- Disable the pure SSH transfer protocol.

Remove them afterwards:

```bash
git config --unset lfs.allowincompletepush
git config --unset lfs.skipdownloaderrors
git config --unset lfs.fetchexclude
git config --unset lfs.sshtransfer
```

### Checking your settings

```bash
git lfs env
git lfs ls-files --all --long
```

## Etiquette

- Back up `.git/lfs/objects` before deleting it. It may hold files that were never pushed.
- Run `git lfs prune --dry-run --verbose` before pruning. Note that `git lfs prune --force` deletes **all** pushed objects (including those needed by your currently checked out ref), so prefer plain `git lfs prune` unless you specifically want to clear them too.
- Avoid `git config --global credential.helper store`. It saves passwords unencrypted.
- `git lfs S3` is not a command. S3 storage needs an LFS server or a custom transfer agent.

## Configuration

Git LFS reads settings from your Git config files. A repository can also share some settings in a `.lfsconfig` file at its root. Your local Git config overrides `.lfsconfig`.

### Server and remotes

| Key | Description | Default |
| --- | --- | --- |
| `lfs.url` | Sets the LFS server address. | Derived from the clone URL |
| `lfs.pushurl` | Sets a separate address for uploads. | Uses `lfs.url` |
| `lfs.remote.searchall` | Searches every remote for objects not found the usual way when set to `true`. | `false` |

### Transfers

| Key | Description | Default |
| --- | --- | --- |
| `lfs.concurrenttransfers` | Number of parallel transfers. | `8` |
| `lfs.transfer.maxretries` | Retries per object. | `8` |
| `lfs.activitytimeout` | Seconds to wait for network activity. | `30` |
| `lfs.sshtransfer` | SSH transfer mode: `negotiate`, `always`, or `never`. | `negotiate` |

### Push, fetch, and prune

| Key | Description | Default |
| --- | --- | --- |
| `lfs.allowincompletepush` | Lets a push continue with missing objects. | `false` |
| `lfs.fetchinclude` | Comma-separated path patterns to download. | *(unset)* |
| `lfs.fetchexclude` | Comma-separated path patterns to skip when downloading. | *(unset)* |
| `lfs.skipdownloaderrors` | Lets checkout continue after a failed download (files may stay as pointers while Git reports success). | `false` |
| `lfs.pruneverifyremotealways` | Makes `git lfs prune` check the remote server before deleting local objects. | `false` |

### Sharing settings with the team

Only a subset of keys work in `.lfsconfig` for security reasons. For example, to set a custom server:

```bash
git config -f .lfsconfig lfs.url https://lfs.example.com/foo/bar/info/lfs
```

Commit `.lfsconfig` so everyone on the team shares the same configuration.

## GitHub references

1. [git-lfs/git-lfs](https://github.com/git-lfs/git-lfs)
2. [Releases](https://github.com/git-lfs/git-lfs/releases)
3. [git-lfs manual](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs.adoc)
4. [git-lfs-config](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-config.adoc)
5. [git-lfs-install](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-install.adoc)
6. [git-lfs-fetch](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-fetch.adoc)
7. [git-lfs-pull](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-pull.adoc)
8. [git-lfs-checkout](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-checkout.adoc)
9. [git-lfs-push](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-push.adoc)
10. [git-lfs-prune](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-prune.adoc)
11. [git-lfs-ls-files](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-ls-files.adoc)
12. [git-lfs-env](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-env.adoc)
13. [git-lfs-faq](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-faq.adoc)
# git-lfs-playground
