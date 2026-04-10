# Git Internals: Files, Directories, and How They Fit Together

## Overview

Git is a **content-addressable filesystem** built on a simple but powerful object model. Everything Git tracks — files, directories, commits, tags — is stored as an *object* in a local database inside the `.git` directory. Understanding that structure demystifies how Git achieves branching, merging, and history traversal so efficiently.

---

## The `.git` Directory

When you run `git init`, Git creates a `.git/` folder at the root of your repository. This is the entire repository — the working tree is just a checked-out view of it.

```
.git/
├── HEAD
├── config
├── description
├── hooks/
├── info/
│   └── exclude
├── objects/
│   ├── info/
│   └── pack/
└── refs/
    ├── heads/
    ├── remotes/
    └── tags/
```

---

## The Four Core Object Types

All Git objects live in `.git/objects/`. Each object is identified by the **SHA-1 hash** of its content (40 hex characters). The first 2 characters form a subdirectory; the remaining 38 are the filename.

```
.git/objects/
├── 4b/
│   └── 825dc642cb6eb9a060e54bf8d69288fbee4904   ← an empty tree
├── a1/
│   └── b2c3d4e5f6...                             ← some blob
└── pack/
    └── *.idx / *.pack                            ← packed objects
```

### 1. Blob — File Content

A **blob** stores the raw content of a file. No filename, no metadata — just bytes.

```
Type:    blob
Content: <raw file bytes>
SHA-1:   hash("blob <size>\0<content>")
```

Two files with identical content share **one blob**, regardless of their names or locations. This is how Git avoids duplication.

### 2. Tree — Directory Snapshot

A **tree** maps names and modes to blob or sub-tree SHA-1s. It represents a directory at a point in time.

```
Type:    tree
Content:
  100644 blob a1b2c3...  README.md
  100644 blob d4e5f6...  main.py
  040000 tree 9f8e7d...  src/
```

Trees are recursive: a tree can reference other trees, forming the full directory hierarchy.

### 3. Commit — Snapshot + Metadata

A **commit** wraps a top-level tree with authorship metadata and a pointer to parent commit(s).

```
Type:    commit
Content:
  tree   9f8e7d...          ← root tree of this snapshot
  parent a1b2c3...          ← previous commit (none for initial commit)
  author  Chuck <c@sd.edu> 1713000000 -0700
  committer Chuck <c@sd.edu> 1713000000 -0700

  feat: add signal processing module
```

A merge commit has **two or more parents**. The commit graph is a DAG (Directed Acyclic Graph).

### 4. Tag — Named Pointer (Annotated)

An **annotated tag** is a full object containing a pointer to a commit, a tagger identity, and a message. Lightweight tags are just refs (see below), not objects.

```
Type:    tag
Content:
  object  a1b2c3...
  type    commit
  tag     v1.0.0
  tagger  Chuck <c@sd.edu> ...

  Release v1.0.0
```

---

## How Objects Chain Together

```
Commit ──► Tree ──► Blob  (README.md)
            │
            ├──► Blob  (main.py)
            │
            └──► Tree  (src/) ──► Blob  (signal.py)
                                └──► Blob  (utils.py)
```

Each commit is a **complete snapshot**, not a diff. Git computes diffs on the fly by comparing trees. History is a linked list of commits pointing backward through time.

---

## Refs: Human-Readable Names for SHA-1s

Refs are plain text files containing a 40-character SHA-1 (or a symbolic ref). They live under `.git/refs/`.

```
.git/refs/
├── heads/
│   ├── main          ← "main" branch → points to latest commit on main
│   └── feature/foo   ← a feature branch
├── remotes/
│   └── origin/
│       └── main      ← remote-tracking branch
└── tags/
    └── v1.0.0        ← lightweight tag
```

### HEAD

`.git/HEAD` is a **symbolic ref** — it usually points to a branch ref, not a commit directly:

```
ref: refs/heads/main
```

In **detached HEAD** state, it holds a raw SHA-1 instead:

```
a1b2c3d4e5f6...
```

When you `git commit`, Git:
1. Writes a new commit object.
2. Updates the ref that `HEAD` points to (e.g., `refs/heads/main`) to the new SHA-1.

---

## The Index (Staging Area)

`.git/index` is a binary file — the **staging area** — that sits between the working tree and the object database. It tracks:

- File paths
- Modes and sizes
- Blob SHA-1s for staged content
- Merge conflict markers (stages 1/2/3 during conflicts)

```
git add file.py
  → Hashes file.py content → stores blob in objects/
  → Updates index entry for file.py to new SHA-1

git commit
  → Builds tree objects from index
  → Creates commit object pointing to root tree
  → Advances HEAD's branch ref
```

---

## Pack Files

Loose objects (one file per SHA-1) work fine for small repos, but Git periodically **packs** them into binary pack files for efficiency:

```
.git/objects/pack/
├── pack-abc123.idx    ← index: maps SHA-1 → offset in .pack
└── pack-abc123.pack   ← deltified storage of many objects
```

Pack files use **delta compression** — storing objects as diffs against similar objects — achieving dramatic space savings. `git gc` triggers packing, as does `git clone` (remotes send pack streams).

---

## Config and Other Key Files

| File/Dir | Purpose |
|---|---|
| `.git/config` | Repo-local configuration (remotes, branch tracking, user overrides) |
| `.git/COMMIT_EDITMSG` | Message from the last commit (used by editor hooks) |
| `.git/MERGE_HEAD` | Present during a merge; SHA-1 of the branch being merged in |
| `.git/ORIG_HEAD` | Saved HEAD before a destructive operation (merge, rebase, reset) |
| `.git/FETCH_HEAD` | SHA-1s fetched in the last `git fetch` |
| `.git/hooks/` | Shell scripts triggered by Git events (pre-commit, post-merge, etc.) |
| `.git/info/exclude` | Repo-local gitignore (not committed) |
| `.git/logs/` | Reflog: history of all ref movements, enabling `git reflog` recovery |

---

## End-to-End Flow: `git commit`

```
Working Tree  →  Index (git add)  →  Object DB (git commit)
                                         │
                               ┌─────────┴──────────┐
                               │                    │
                           Blob objects         Tree objects
                           (file content)       (directories)
                                │                    │
                                └────────┬───────────┘
                                         │
                                   Commit object
                                         │
                                  HEAD ref updated
```

---

## Useful Plumbing Commands for Exploration

```bash
# Show type and content of any object
git cat-file -t <sha1>       # type: blob/tree/commit/tag
git cat-file -p <sha1>       # pretty-print content

# List contents of a tree
git ls-tree HEAD
git ls-tree -r HEAD          # recursive (all files)

# Show current index
git ls-files --stage

# Find the SHA-1 of a file's blob
git hash-object path/to/file

# Walk the full object graph from HEAD
git log --graph --oneline

# Inspect pack files
git verify-pack -v .git/objects/pack/*.idx
```

---

## Summary

| Concept | Storage Location | Contains |
|---|---|---|
| File content | `.git/objects/<sha>/` (blob) | Raw bytes |
| Directory snapshot | `.git/objects/<sha>/` (tree) | Name → SHA-1 mappings |
| Commit | `.git/objects/<sha>/` (commit) | Tree + parents + message |
| Branch pointer | `.git/refs/heads/<name>` | Commit SHA-1 |
| Current branch | `.git/HEAD` | Symbolic ref or SHA-1 |
| Staging area | `.git/index` | Binary tree of staged blobs |
| Packed objects | `.git/objects/pack/` | Deltified bulk storage |

Git's elegance comes from this small set of primitives — four object types, a ref namespace, and an index — composing into a fully distributed version control system with cheap branching and complete history.
