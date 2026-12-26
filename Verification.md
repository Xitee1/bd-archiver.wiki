# Verification

`verify` checks readable disc contents without repairing or changing the
payload. It supports raw and DAR layouts, including packed and legacy discs.

```bash
# Disc in the auto-detected drive.
bd-archive verify

# A specific drive, mounted/prepared disc root, or optional ISO image.
bd-archive verify /dev/sr0
bd-archive verify /mnt/disc
bd-archive verify /data/archive/discs_2026-10-11_1530/disc_0001
bd-archive verify /data/archive/discs_2026-10-11_1530/disc_0001.iso
```

For a copied disc, pass the copied **disc root**, including checksums and
recovery files. For an ISO, pass the image file; the `discs_...` folder of a create run is not
expanded into its disc folders or images by `verify`. That expansion belongs to `extract -i`.

## How checks are selected

Current raw discs are recognized by the `.bd-archive/raw-v3` marker; their
checksums and recovery files are under `.bd-archive/`, and the root `README.txt`
is not payload. Older raw discs are recognized by `recovery.par2` or
`checksums.sha512` at the disc root, or under `.bd-archive/` for the oldest
layout; no marker is required for them. Root verification files take precedence
over metadata-like names inside the payload folder.

PAR2 is preferred when present. bd-archive compares the data with the block
checksums stored in the PAR2 files and checks every recovery block, without a
second full SHA-512 read. This needs no `par2` program. A PAR2 failure does not
fall back to SHA-512 to hide damaged recovery information.

Files are read once and one after another in name order, to avoid competing
reads and repeated seeks on optical drives. This also applies to post-burn
checks and verification of folders and ISO images.

One live line each shows the progress of loading the recovery data and of
scanning the files: percentage, average throughput, remaining time and the file
currently being read, for example:

```text
Scanning: 17.6%  |  34.2 MiB/s  |  ETA 19m08s  |  disc_0001/channels/UC0s46sfQ…/tPbN5XSTOjs.mkv
```

Intact files produce no output of their own. Damaged, missing and unreadable
files are each reported once on a permanent line above the live line, with the
path relative to the disc root:

```text
[WARN]  photos/2024/IMG_0001.jpg - damaged (found 3 of 17 blocks)
[WARN]  photos/2024/IMG_0002.jpg - missing
[WARN]  photos/2024/IMG_0003.jpg - unreadable (Input/output error)
Scanning: 94.9%  |  24.6 MiB/s  |  ETA 1m36s  |  photos/2024/IMG_0004.jpg
```

The file name is shortened in the middle to fit the terminal width. Terminals
update in place; redirected logs update at most every five seconds, plus
completion, list problem files the same way and do not show the file being read.
The ETA covers the current scan and changes with the drive speed.

### Damaged and unreadable data

A read error does not end the check of a file. Unreadable data counts as damaged
at its position, and everything else is still read and checked. The result shows
the number of separate damaged spots, how much of them could not be read, and how
many of the readable recovery blocks a repair needs:

```text
[WARN]  1 damaged spot (512.0 KiB unreadable), repair possible
[INFO]  Recovery blocks needed: 2 of 78 (3%)
```

Each recovery block rebuilds one damaged data block, wherever the damage is. The
disc is repairable as long as no more blocks are needed than are available.
Damage inside the recovery files reduces the available blocks. If only the
recovery files are damaged, the message says that all files are intact; the
result is still REPAIRABLE, because the disc is not.

A drive may retry an unreadable place for seconds or minutes. bd-archive never
requests the same place twice and skips 64 KiB at a time, the size of one
Blu-ray error correction unit. In larger damaged areas the skipped length grows
with a quarter of what the area already lost, so even a disc that is unreadable to
its end needs only about 60 failing reads. A large damaged area is therefore
reported up to a quarter larger than it is.

Without PAR2:

- Raw discs use their SHA-512 manifest and require it to cover all payload files.
- DAR slices and unprotected catalogs use sibling `.sha512` files.
- Packed discs can mix PAR2-protected archives with checksum-only archives.

Missing, empty or malformed manifests, missing payload, hash mismatches and a
directory with nothing verifiable fail verification. Python performs SHA-512
checks; the external `sha512sum` program is not needed for `bd-archive verify`.

### Limits of a successful check

PAR2 verifies its recorded files, not every possible object on a disc. Raw PAR2
protects non-empty file contents, not empty files, directories or filesystem
metadata. To additionally check all raw manifest entries, run from the disc root:

```bash
sha512sum -c .bd-archive/checksums.sha512
```

For raw discs with root-level metadata, use `sha512sum -c checksums.sha512`.

In current DAR creation, PAR2 is generated for data slices, not the isolated
catalog. The verifier skips a separate catalog SHA-512 pass for a generation
that has PAR2 indices in the same folder. To explicitly check a catalog sidecar,
change into its archive folder and use `sha512sum -c` on that sidecar.
`extract` separately checks collected isolated catalogs before using them.

An OK result means the checks performed passed. It does not prove that you have
all discs or all generations of an archive, and it does not replace a trial
restore. `extract -i` checks staged slices but only fetches PAR2 when they fail;
use `verify` as well to inspect recovery data before burning.

## Exit codes

| Code | Meaning after an integrity check |
| --- | --- |
| `0` | OK: checked data is intact |
| `1` | REPAIRABLE: damage that the disc's recovery data can repair |
| `2` | BROKEN: damage cannot be repaired with available recovery, or verification is missing/invalid |

Operational failures such as a nonexistent path, missing dependency or mount
failure also exit with **1**. Read the diagnostic output before treating code 1
as proof that repair is possible. Ctrl+C/EOF cancellation through the top-level
handler exits with 130; invalid CLI syntax uses argparse's exit code 2.

## Check all prepared discs

For default folder output, this loop stops at the first non-OK result:

```bash
for disc in /data/archive/discs_2026-10-11_1530/disc_*/; do
  bd-archive verify "$disc" || break
done
```

For optional ISO output:

```bash
for iso in /data/archive/discs_2026-10-11_1530/disc_*.iso; do
  bd-archive verify "$iso" || break
done
```

ISO checks require working udisks2, D-Bus and mount permissions. Each image is
loop-mounted read-only and detached afterwards. On a physical disc, the tool
tries a normal mount, then udisks2 when available.

For damage, copy the data with automatic repair: see [Restoring](Restoring) for
raw discs and DAR archives.
