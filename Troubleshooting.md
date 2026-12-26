# Troubleshooting

Start with `bd-archive --version` and the relevant command's `--help`. Keep the
full diagnostic output and command when reporting a problem, omitting private
paths if necessary.

## Command or dependency not found

After a `uv tool` install, run `uv tool update-shell` and restart the shell if
`bd-archive` is not on PATH. The Python environment does not contain the external
system tools; install the missing executable's package. See [Installation](Installation)
for the per-command table and the `par2`/`dvd+rw-mediainfo` exceptions.

## No drive or no writable capacity

Use an existing optical block device, such as `-D /dev/sr0`. `verify` takes the
device as a positional target instead. If several drives exist, choose the one
holding the disc. For creation without media or a drive, specify `-b BYTES`.
An unreadable/blank disc cannot be verified as an archive.

For a blank, unformatted BD-RE, `create` and `burn` ask whether to
[format it](Burning#first-use-of-a-bd-re). Keep the disc in the selected drive
while answering. If formatting fails or the drive still reports no writable
capacity, the command stops, even with `burn --skip-fit-check`.

## Raw data does not fit

Raw `create` plans the source across discs, so a large source simply needs
several discs. Each unit must fit on a disc together
with attachments, metadata and the `-r` recovery data (5% by default).
If one does not, choose finer `--group-by` grouping, a smaller `-r`, larger
media, or use `-m dar` to split the archive into slices. `-r 0` deliberately
removes repair capability; it does not remove checksums.

A very large file count can hit the automatic PAR2 planner's 32,768 non-empty-file
limit. A DAR archive reduces those files to slices for recovery purposes.

## Raw creation rejects a path or reports source changes

Use separate, non-overlapping source, output and workdir trees. Keep the
selected files unchanged until creation finishes; a change detected while
hashing, generating recovery or measuring a disc stops creation and removes
that disc; discs finished before it are kept. Unsupported links, special files and line-break filenames are
rejected. Metadata-like names are allowed inside the source, but an attachment's
name cannot collide with `-n` or the disc-root metadata.

If `burn` reports a changed disc folder after you kept the source, a hardlinked
source file was probably edited; create the disc again. When removing archived
units, `create` refuses and removes nothing if a selected unit changed after the
scan. See [Raw data discs](Raw-data-discs).

## Hardlinks within the selected source

Creation stops when multiple selected regular-file names refer to the same inode
on the same filesystem. The error lists conflicting relative paths. This applies
to raw and DAR creation, with either folder or ISO output. External hardlinks do
not count, and neither do paths explicitly deferred by DAR auto-deferral.

Select a source containing only one of the linked names, or explicitly prepare
independent copies if duplicate content on disc is intentional. Reflink copies
are independent files and remain allowed. The program does not alter your source
or silently convert hardlinks.

## Output already contains a catalog or files of an earlier run

Every run writes to its own `discs_<date>_<time>` folder, so one output directory
can hold several runs. DAR creation still refuses to overwrite an existing catalog
of the same name and generation; use another output directory or `-n`. It also
stops when the workdir holds files of an interrupted DAR run; remove them or use
another `-w`. Two runs started within the same minute need different outputs.

Creation has no resume option. A raw run that stops early keeps its finished
discs ready for burning; create the remaining ones with a new run. A DAR folder
set without a valid `manifest.json` is incomplete and cannot be burned.

## No prepared discs found

`burn -i` and `extract -i` take the `discs_<date>_<time>` folder of one run, not
the output directory above it. `create` prints the path at the end.

## Prepared disc folder changed

Keep the complete `discs_...` folder together, preserving file names, permissions and mtimes
when copying it. `burn` rejects added, removed, resized or retimestamped files,
as well as links and special entries. Recreate changed sets,
or burn deliberate changes with `--accept-folder-changes` (see
[Burn changed disc folders](Burning#burn-changed-disc-folders)).
These metadata checks do not detect every form of corruption; use `verify`
for integrity checks. Keep prepared files unchanged throughout burning.

## Disc is reported too large

For sets of several discs, `burn` compares media capacity with the capacity the
set was planned for and rejects more than 5% excess. Use the intended media class. `--skip-fit-check`
overrides this but also disables the too-small check. Single-disc sets permit
unused space. See [Burning](Burning).

## Drive is busy or locked

Close applications using the drive, such as ripping or burning programs. The
burn command offers a retry; optional `lsof` can identify holders of the optical
or associated SCSI device. The program does not close other applications for you.

## Burn stalls and fails with INVALID ADDRESS FOR WRITE

Typical growisofs output before the failure: the written byte count stops
changing for several seconds while the status shows `@0.0x`, `RBU 0.0%` and
`UBU 0.0%`, then:

```text
:-[ WRITE@LBA=...h failed with SK=5h/INVALID ADDRESS FOR WRITE]: Invalid argument
:-( write failed: Invalid argument
```

The source stopped delivering data (`RBU 0.0%`), the drive's buffer ran empty
(`UBU 0.0%`), and after the stall the drive no longer accepted the write
position. growisofs waits for data without limit; the refusal comes from the
drive. The session is closed at that point and the disc is unusable: burn the
image again on fresh media with `--start N`.

Fix the source, not the drive: raise the ring buffer, for example
`--buffer 1G`, when the source is a NAS, a hard disk busy with other work or
another slow or unreliable storage; copy the prepared folders or images to
local, idle storage before burning; keep the source free of other heavy I/O
during the burn. A lower speed (`-S`) stretches the buffer but does not bridge
a pause longer than the buffer lasts. See [Burning](Burning).

If growisofs instead stops at startup with `unable to anonymously mmap`, the
buffer could not be allocated: lower `--buffer`, or raise the locked-memory
hard limit (`ulimit -Hl`) if it lies between 48 MiB and the buffer size on a
system where bd-archive cannot adjust it.

## Write timeout or timeout helper activation failure

`burn` gives write commands at least 180 seconds by default. Use
`--write-timeout 900` for a longer minimum. This does not extend the separate
mount, flush, calibration or close-session timeouts. A kernel write timeout can
still mean a stuck drive or connection fault; save growisofs output and kernel
messages rather than assuming that more waiting will always help.

If the helper is missing after updating an editable checkout, install the native
build requirements and rebuild from the checkout:

```bash
uv tool install --force --editable .
```

Wrong-architecture or incompatible-libc libraries must be rebuilt for the target
machine. The startup check also rejects static/non-ELF wrappers, setuid/setgid
or file-capability growisofs binaries, and pre-existing `LD_PRELOAD` or `LD_AUDIT`
overrides. Resolve the reported installation or launch configuration; the tool
never silently burns without its timeout helper. It makes no automatic changes
to system permissions or global settings. See [Installation](Installation).

## Mounting fails or the tray stays open

After burning, eject/reload lets the kernel recognize the changed medium. Push
a slim-drive tray in manually. Once loaded, the tool retries mounting before
offering another prompt. The burned disc is also detected in another drive; see
[Verify in another drive](Burning#verify-in-another-drive).

ISO operations need udisks2, D-Bus and the required Polkit permission. Physical
mounts first try `mount`, then `udisksctl` if available. Headless sessions and
containers may not have a usable service or policy. Check the reported mount
error; see [Docker](Docker) for container limits.

## Verification returns 1

Read the message: 1 can mean PAR2-repairable damage **or** an operational failure
such as a missing dependency or failed mount. Standalone verification does not
repair anything; `extract` copies the disc with automatic repair. After a new
burn, `burn` asks whether to keep a disc with repairable damage. See
[Verification](Verification) and [Burning](Burning#verification-failures).

## Verification or copying seems to hang at one file

The drive is probably retrying an unreadable place, which can take minutes. A
warning names the file as soon as the first place is given up. The scan then
continues behind it and skips larger parts if the damaged area is large. See
[Damaged and unreadable data](Verification#damaged-and-unreadable-data).

## Restore refuses the output directory

Raw discs are only refused if one of their files already exists in the output; the
message names it. Move that file or choose another directory. Discs created with the
same `--attach` files each contain them, so copy such discs into separate directories.

For DAR archives, use an empty directory, or a previous restore of the same chain identified by
`.bd-archive-extract`. Restore overwrites existing files. Do not add a marker to
bypass this check for unrelated data. The chain name must match the supplied
archive. Use a fresh directory to restore a different chain or historical state.

## Restore seems to wait forever after a disc

It is collecting an open-ended set. Insert another disc, or press **e** while
waiting to begin extracting the collected generations. The initial disc and
repair reinsertions use explicit prompts. See [Restoring](Restoring).

## RAM or disk workdir fills

All collected slices remain in staging until restoration finishes. Move the
workflow to a sufficiently large dedicated workdir and rerun; the program does
not fall back automatically from an explicit tmpfs path. Budget restored output
space as well. See [Storage and layout](Storage-and-layout).

## Partial restore restores nothing

Without disc 1, DAR needs the last disc of the set, which carries the slice
layout, and a complete catalog: the isolated catalog via `--catalog`, or every
disc holding part of the catalog at the end of the archive. Supply them, or
start from disc 1. See [Restoring](Restoring#restore-from-a-partial-set).

## Old corruption report or damaged staged slice keeps reappearing

A later clean extraction does not remove an earlier `corrupted-files.txt`;
it does remove `missing-files.txt` once everything has been restored.
Existing staged slices are also reused, so replacing an ISO does not itself
force a fresh copy. Compare the current run's diagnostics with the report's
timestamp. A fresh output/workdir provides an independent retry without reusing
old slices or reports.

## Base catalog or packed archive conflicts

`--base` must point to an existing catalog slice with the same name as `-n`.
`--pack-with` must contain DAR data, leave room for a first slice, and not already
contain this new name/generation. A changed chain name is a different archive;
renaming files is not a substitute for an incremental. See
[Incrementals and packing](Incrementals-and-packing).
