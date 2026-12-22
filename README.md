# libun

libun is an integrity recorder, fingerprinting each item under a folder so that any later drift can be listed precisely.

## Where it helps

Backups on USB disks, mirrored picture collections and hand-delivered build outputs raise an identical question about fidelity. Matching lengths and dates prove very little.

## Commands

```sh
libun make ~/archive > archive.sha
libun verify archive.sha /mnt/mirror/archive
libun diff january.sha march.sha
```

Comparing two lists works offline, which lets distant offices exchange them and never ship the data.

## File layout

One record per row: hex hash, a double space, then the relative location, ordered bytewise. This is the same layout `sha256sum` writes, so existing tools can check a manifest without libun installed. Paths containing newlines are escaped the way GNU coreutils does it.

## Speed

Files are read in one megabyte blocks by a pool of threads, four by default. On a spinning disk, set `--jobs 1`; parallel reads make the head seek and the run takes longer. A cache keyed on inode, size and modification time skips unchanged files when you pass `--quick`, at the cost of missing silent corruption, which is often the thing you wanted to catch.

## What verify reports

- `changed` for a path whose digest differs.
- `missing` for a listed path that is gone.
- `extra` for a file the manifest has never seen.
- `moved` when a missing digest reappears under another name.

Pairing moves avoids a wall of alarming output after someone renames a folder.

## Exclusions

Patterns in a `.hasrokignore` file at the root are honoured, using the same globbing as your shell. Symbolic links are recorded as links with their target text and are never followed, which keeps a link to `/` from turning a small job into a very long one.

## Exit status

A clean comparison yields zero, discrepancies yield one, and unreadable entries yield two.

## Signing

The manifest proves consistency, not origin. If you need the latter, sign the file with `ssh-keygen -Y sign` or your usual key tool and ship the signature next to it.

## Scaling up

A library of a few hundred thousand photos produces a manifest of some tens of megabytes, which compresses well and loads quickly. Progress is written to standard error as files and bytes completed, leaving standard output clean for redirection. Interrupting `make` leaves no partial file behind when you use `-o`, because the result is written under a temporary name and renamed at the end.

## Cross platform trees

macOS stores some accented names in a decomposed Unicode form, while Linux keeps whatever bytes it was given. A naive comparison then reports the same photo as both missing and extra. `--normalize` compares names after NFC conversion and notes how many matched only that way.

## A routine that works

Make the manifest at the source before copying, store a second copy of it away from the data, and verify on the destination after the drive has been unplugged and reattached. Verifying immediately may read from the operating system cache and prove nothing about what reached the platter.

## Empty directories

Directories are not listed, so an empty folder that disappears goes unnoticed; pass `--dirs` if that matters to you.
