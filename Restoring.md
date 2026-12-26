# Restoring

`extract` restores DAR archives and [copies raw discs](#copy-raw-discs), with
automatic PAR2 repair for both. It recognizes the disc type by itself. All other
sections of this page describe DAR archives.

Choose an empty output directory and plan room for **all collected slices plus
the restored data**. Slices accumulate until disc collection is complete.
Input disc folders must be separate from both output and workdir; overlapping
paths are rejected before creating output or staging files.

## Restore from disc folders or images

```bash
# All prepared discs from one create run.
bd-archive extract -o /data/photos-restored -i /data/photos-gen1/discs_2026-10-11_1530

# A full archive and its next generation.
bd-archive extract -o /data/photos-restored \
  -i /data/photos-gen1/discs_2026-10-11_1530 /data/photos-gen2/discs_2026-11-02_0915
```

These are alternative examples; use a fresh target for an independent restore.
`-i` / `--input` accepts individual DAR disc folders, ISO files, or the
`discs_<date>_<time>` folders of create runs. These expand to their sorted
`disc_NNNN/` folders or `disc_*.iso` files, as do `discs/` and `images/` folders of
older versions. Mixed folder/ISO sets in one directory are refused. Duplicate paths
are removed. Supply `-i` once followed by all desired paths; `--iso` remains
a compatible alias.

Folders are read directly; only ISO files are mounted through udisks2. There
are no disc-change prompts, though
a chain picker or incomplete-chain confirmation can still appear. `-i` and
`-D` are mutually exclusive. DAR archives require `dar` and `par2` even when
checksum-only, plus `udisksctl` for images.

## Copy raw discs

The files on a raw disc can be opened and copied directly. `extract` adds a check
of every file and an automatic repair:

```bash
# The disc in the auto-detected drive.
bd-archive extract -o /data/photos-copy

# Prepared or mounted disc folders, ISO files or all raw discs of a create run.
bd-archive extract -o /data/photos-copy -i /data/archive/discs_2026-10-11_1530
```

- Copies the archive folder and the attachments with their paths and modification
  times. Checksums, recovery data and the generated README stay on the disc.
- Always copies the whole disc, because the recovery data covers all files together.
- Reads an intact disc once and compares every file with the disc's SHA-512
  checksums while copying.
- Fills unreadable places with zeros, so every file keeps its size, and then
  repairs the copy with the recovery data on the disc. Repaired files are checked
  against SHA-512 again.
- If the recovery data is missing or not enough, keeps the damaged files with their
  gaps, names each of them and exits with 1.

Existing files are never overwritten: if a file of the disc already exists in the
output, nothing is copied from this disc and the file is named. Otherwise the output may
contain other files, so several raw discs can be copied into the same folder one
after the other. A drive copies one disc per run; `-i` copies all given discs.
Raw and DAR discs cannot be combined in one run.

The output is grouped into sections. An intact disc only shows the first and the last
one. This disc had one unreadable place, which was repaired:

```text
── Copy raw disc 1 ──

[INFO]  Copying & Checking 4 files (76.6 MiB)
[WARN]  Films/Holiday/beach.mkv - unreadable (Input/output error)
Copying & Checking: 100.0%  |  741.2 MiB/s  |  ETA 0m00s
[WARN]  4 files checked: 3 ok, 1 damaged


── Checking the recovery data ──

Loading: 100.0%  |  364.2 MiB/s  |  ETA 0m00s
Scanning: 100.0%  |  801.5 MiB/s  |  ETA 0m00s
[WARN]  1 damaged spot (found 1481 of 1495 blocks), repair possible

Loading "recovery.par2".
Loaded 11 new packets
Loading "recovery.vol000+101.par2".
Loaded 101 new packets including 101 recovery blocks

Recovery set: 4 files with recovery data, 0 files without recovery data.
The block size used was 40152 bytes.
The total size of the data files is 80300008 bytes.

Verifying source files:
Scanning: 100.0%  |  2.6 GiB/s  |  ETA 0m00s
Scanning extra files:

You have 1989 out of 2003 data blocks available, 14 are damaged.
You have 101 out of 101 recovery blocks available.
Need 14 out of 101 recovery blocks to repair the damaged data blocks.


── Repair ──

[INFO]  Repairing 1 file with 14 recovery blocks:
        Films/Holiday/beach.mkv (14 of 1495 blocks damaged)
Computing Reed Solomon matrix.
Constructing: done.
Solving: done.
Repairing: 100.0%
Wrote 60000000 bytes to disk


── Verifying repaired files ──

Scanning: 100.0%
Repair complete.


── Result ──

[  OK]  1 file repaired
[  OK]  4 files copied
[  OK]  Copy complete: /data/films-copy
```

If the recovery data is not enough, the check names how many blocks are missing, no
repair is started and the result lists every file that is still damaged:

```text
Not enough recovery blocks available, need 100 but only 78 are available.
```

The output needs free space for all files of the disc. A repair additionally
needs the size of the damaged files, and the size of the recovery data if that is
partly unreadable too. Without this space, the unrepaired copy is kept.

## Restore from physical discs

```bash
bd-archive extract -o /data/photos-restored -D /dev/sr0
```

Omit `-D` to use drive auto-detection. Insert the first disc and confirm. For
each disc, the tool stages its slices and checksums, collects any available
isolated catalog, ejects the disc, then checks the local copies.

After the first disc, it automatically polls for another disc. Insert discs
from the chosen chain in any order. When all wanted discs have been collected,
press **e** while waiting to begin extraction. This is not a yes/no prompt after
every disc. With non-TTY input, send `e` followed by a newline.

## Generations and shared discs

The first accepted disc establishes the chain from DAR filenames. If it contains
several chains, a numbered picker asks which to restore. Other chains are ignored.
A shared disc containing multiple generations of the chosen chain contributes
all of them.

When collection ends, generations are extracted in ascending order. Later file
versions overwrite earlier ones, and DAR applies recorded deletions. To restore
a specific historical state, collect the full chain only through that generation.

The source directory's contents are restored under `-o`; DAR mode does not add
the raw mode's extra source-folder wrapper.

## Damaged slices

Staged slices are checked with SHA-512. On failure, the tool asks for the affected
physical disc again, reopens the folder, or remounts the ISO. It fetches that slice's PAR2 files and
attempts repair locally. An intact PAR2 result can be accepted even if the
SHA-512 sidecar disagrees; an actual repair is checked again with SHA-512.
The source disc, folder or image is not modified; repair operates on staging.

An invalid isolated catalog is discarded from staging. It can be collected
again from a disc that carries a copy; current sets put it on disc 1 only. The
embedded master catalog is in the final DAR slice.

For missing generations, the tool warns before extracting an incomplete chain.
Missing generations can mean missing file contents and unapplied deletions.

## Restore from a partial set

The full set is not required. Supply the discs you have; `extract` restores the
files stored on them:

```bash
# Disc 5 and the last disc (11) of a set, with the catalog from the create output.
bd-archive extract -o /data/photos-restored \
  -i /data/photos-gen1/discs_2026-10-11_1530/disc_0005 \
     /data/photos-gen1/discs_2026-10-11_1530/disc_0011 \
  --catalog /data/photos-gen1/Photos-gen1-catalog.0001.dar

# The same from physical discs: insert disc 5 and disc 11, then press e.
bd-archive extract -o /data/photos-restored \
  --catalog /data/photos-gen1/Photos-gen1-catalog.0001.dar
```

What can be restored depends on which discs of a generation are supplied. This
follows from DAR's archive format:

| Discs supplied | Result |
| --- | --- |
| Disc 1, optionally followed by further discs in order | Everything up to the first missing disc; no catalog needed |
| Any subset that includes the last disc | Every file stored completely on the supplied discs, read through a catalog (see below) |
| Disc 1 and further discs with a gap, without the last disc | Everything up to the first missing disc |
| Neither disc 1 nor the last disc | Nothing; the last disc carries the slice layout |

The isolated catalog is on disc 1. `create` also writes it to its output
directory as `<name>-gen<N>-catalog.0001.dar`; keep that small file in your
regular backup. Without disc 1, pass it with `--catalog`, one file per
generation. A catalog of another chain is refused.

Without an isolated catalog, `extract` uses the catalog at the end of the
archive. With many files it starts on an earlier disc than the last one; if a
disc holding part of it is missing, nothing can be restored that way.

Whenever DAR cannot open the archive for a partial set (the last disc or part
of the catalog is missing) and disc 1 is present, `extract` falls back to
restoring everything up to the first missing disc.

Before restoring a generation with missing discs, `extract` names the missing
slices and asks for confirmation. DAR runs without a terminal, so it skips
missing slices unattended instead of waiting for a disc.

Afterwards `<output>/missing-files.txt` lists the content that was not restored,
and the exit code is `1`. Empty placeholder files that DAR leaves for unread
files are removed, so a partial restore does not look complete. A listed file
that still exists in the output was cut off at a disc boundary; treat it as
unusable. Folders whose entry is on a missing disc are restored with their
permissions and times, but without extended attributes, ACLs and chattr flags;
`missing-files.txt` lists them in a section of their own.

A second run into the same output directory needs all discs, including those
already used; otherwise files restored by the first run can be removed. A run that
restores everything removes `missing-files.txt`.

## Understand the result

| Result | What to do |
| --- | --- |
| Exit `0` | No corruption or missing content was reported by this run; inspect the restored files and check that all generations were supplied |
| Exit `1` with `corrupted-files.txt` | Inspect the report of bad-CRC files and/or unrepaired slices; the output contains best-effort restored data |
| Exit `1` with `missing-files.txt` | Content of the collected generations whose discs were not supplied; rerun with all discs, including those already used |
| Exit `1` with a tool/mount/dependency error | Read the diagnostic; extraction may have stopped before producing a report |
| Exit `130` | The operation was cancelled through the top-level Ctrl+C/EOF handler |

If the archive itself restored a file named `corrupted-files.txt` or
`missing-files.txt`, that file stays unchanged and the report is written as
`corrupted-files.bd-archive.txt` or `missing-files.bd-archive.txt` instead.

Both reports cover only the collected generations. A generation that was not
supplied at all appears in neither, so a zero exit code does not prove that the
chain is complete.

## Repeat or resume a restore

The target contains `.bd-archive-extract`, recording its chain name. A non-empty
target is accepted when it is a previous restore of that chain. Existing files
can be overwritten on a rerun, so keep edited or unrelated files elsewhere.
A target belonging to a different chain is refused.

Rerun with all discs/generations needed for the desired final state. Staging
left by an interrupted run can save copying, but chain collection is rebuilt
from the discs/images supplied to the new invocation. Existing staged slices
are reused; changing the source ISO alone does not force them to be recopied.
For a clean retry from replacement media, use a fresh output and workdir.

The default workdir is removed after the extraction loop finishes, including a
completed best-effort restore that reports corruption. Earlier fatal failures
may leave it in place. A custom `-w` workdir is retained. An old
`corrupted-files.txt` is not automatically removed by a later clean run; inspect
its timestamp and the current run's output, or use a fresh target to avoid
confusing old and new results. `missing-files.txt` is removed by a later run
that restores everything.

## RAM staging

```bash
bd-archive extract -o /data/photos-restored \
  -i /data/photos-gen1/discs_2026-10-11_1530 -w /dev/shm/photos-restore
```

Use this only when tmpfs has room for the **entire collected slice set**, catalogs,
repair files and operating overhead. It is not a one-disc rolling buffer. There
is no automatic switch to disk if an explicit RAM workdir fills. Restored files
still go to `-o`; tmpfs can also use swap depending on the host configuration.

See [Storage and layout](Storage-and-layout) for disk-space planning.
