# Raw data discs

Raw mode places the original source folder on one disc, with checksums and
optional PAR2 recovery beside it. Files are directly readable, without DAR or
an extraction step.

```bash
bd-archive create -s /data/media -n Media -o /data/media-disc
```

`-m raw` is optional because raw is the default. `-n` sets the archive name used
in the label and README; the payload folder keeps the source directory's name,
here `media`.

Multisession is not supported and is not planned for the foreseeable future.
You cannot add files to this disc after burning, even if it has unused space.
Collect the files on disk before creation and burn the complete batch together.
See [Multisession support and research](Multisession).

## Larger collections

Use [`prepare`](Preparing-raw-discs) to divide a larger source into disc-sized
folders first. It previews packing alternatives in name, modification-time or
content-date order, supports deferring the last units in that order, and moves
the selected data after confirmation. Then run raw
`create` separately for each resulting folder, using the same capacity; without
`-r`, creation fills the reserved space with recovery data. Preparation stores
no plan or history.

## Choose recovery space

| Setting | Result |
| --- | --- |
| Omit `-r` | Allocate remaining capacity to PAR2, allowing for filesystem/metadata overhead and a safety margin |
| `-r 5` | Request recovery data at 5% of source data |
| `-r 1` through `-r 100` | Request a fixed integer percentage |
| `-r 500M` or `-r 2G` | Request a fixed amount of recovery data (decimal MB or GB) |
| `-r 0` or `-r none` | Write SHA-512 checksums, with no recovery files |

Automatic recovery is allocated in whole blocks and bounded by PAR2 limits, so
some space can remain unused. It can use less than 1% redundancy. If no recovery
block fits, creation stops; reduce the source size, use larger media or explicitly
disable recovery. Raw recovery sizing accepts at most 32,768 non-empty files per disc, for both
automatic and fixed recovery. Fixed recovery uses explicit source/recovery block
counts; rounding to complete blocks can exceed the requested percentage or size slightly.
Its preview measures recovery-size stand-ins before generating recovery data.

PAR2 protects the contents of non-empty files. It does not protect empty files,
directory structure or filesystem metadata. The SHA-512 manifest lists every
source file, including hidden and empty files. See [Verification](Verification)
for how the tool chooses between these checks.

## What fits and what is supported

The payload, checksums, recovery data and filesystem overhead must all fit on
**one disc**. Creation checks the exact filesystem size with `mkisofs -print-size`
after recovery generation and after preparing the final folder. Source-change
checks must pass before `discs/manifest.json` marks the set ready for burning.
With `--iso`, the completed ISO is checked again before publication. Capacity
checks include growisofs's zero padding to a full 32-KiB write block, for both
output formats. Automatic recovery planning includes this rounding before its
safety margin; no intermediate ISO is needed for these checks.

Regular files and directories, including hidden entries and empty directories,
are supported. Symbolic links, special files, and names containing line breaks
are rejected. With recovery enabled, at least one file must be non-empty.

Multiple hardlink names within the source tree are rejected during the initial
scan, before sizing, checksums or recovery generation, for both folder and ISO
output. The error lists the conflicting relative paths. A hardlink outside the
source tree does not cause rejection. Independent copies, including reflinks,
are allowed. Select just one hardlink name, or explicitly create independent
copies if you intend to store the content multiple times on disc.

Keep the source and output/workdir trees separate: neither may contain the
other. Keep the source unchanged until creation finishes. Folder output prepares
`discs/disc_0001/<source-name>/` using a reflink per file when supported, such as
on the same Btrfs filesystem. Otherwise it copies the file normally, retaining
progress reporting for large files. Reflinks share data blocks initially while
copy-on-write keeps later changes to either file independent. File permissions
and modification times are preserved in both cases.

This is automatic and needs no extra option or tool. Each disc reports logical
bytes reflinked, copied and moved; these are not physical SSD write counters.
Permission, storage and I/O errors still abort creation. Checksums and PAR2
still read the source, and recovery files still need to be generated. With
`--iso`, the payload is written directly into the final image as before.

The source folder's name must not collide, ignoring case, with root metadata
names such as `README.txt`, `checksums.sha512`, `recovery.par2`, recovery-volume
names or the former marker name `.bd-archive-raw-v2` (reserved for compatibility).
No marker file is created or required. Those names are allowed *inside* the source folder.

Compression, incrementals, packing, compression previews and deferral require
`-m dar`. Raw mode accepts `-c none`, but rejects `--level` even with `-c none`.

## Read, verify and repair

Open the source folder from the mounted disc, or copy it with your file manager.
This is a UDF + ISO9660/Rock Ridge data disc. Playback on standalone hardware
depends on that player's data-disc and codec support.

Verify the prepared folder or the mounted disc root:

```bash
bd-archive verify /data/media-disc/discs/disc_0001
bd-archive verify /mnt/disc
```

For a manual check of every manifest entry, run from the disc root:

```bash
sha512sum -c checksums.sha512
```

To repair damage, copy the **whole disc**, including hidden metadata and recovery
files, to a writable directory. Change into that copied disc root:

```bash
cd /data/media-disc-copy
chmod -R u+rwX .  # Only if the copy retained read-only permissions.
par2 repair -B. recovery.par2
sha512sum -c checksums.sha512
```

Repair changes the writable copy; it cannot repair a read-only optical disc.
Without recovery files, hashes can identify corruption but cannot reconstruct
lost bytes.

Older raw discs with root-level payload and `.bd-archive/` metadata remain
supported. From their copied disc root, use
`par2 repair -B. .bd-archive/recovery.par2` and
`sha512sum -c .bd-archive/checksums.sha512`.

Next: [Burning](Burning) · [On-disc layout](Storage-and-layout)
