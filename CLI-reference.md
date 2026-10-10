# CLI reference

Use `bd-archive --version` to identify an installation. `bd-archive --help` lists
commands; each command's `--help` describes its arguments.

## prepare

```text
bd-archive prepare -s SOURCE -o OUTPUT [options]
```

Plans and moves units into separate raw-disc sources after preview and a final
`y/N` confirmation. Units fill the discs in name, modification-time or
content-date order; folders use size-weighted date medians. The preview reports
each plan's order consistency and, with content dates, how many files were
dated from metadata. No stored plan, processing history, or automatic resume.

| Option | Default | Meaning |
| --- | --- | --- |
| `-s`, `--source` | Required | Incoming source tree; selected files are moved |
| `-o`, `--output` | Required | New or empty, non-overlapping destination |
| `-n`, `--name` | `Prepared` | Archive name used in printed follow-up commands |
| `-b`, `--bytes` | Detected | Writable capacity in bytes |
| `-D`, `--device` | Auto-detect | Drive for capacity detection |
| `-r`, `--reserve` | `5` (percent) | Keep part of every disc free: `2` (percent of the capacity), `50M`, `1G` or `0`. `create` fills it with PAR2 recovery data, so it decides the redundancy; it also leaves room for files added before `create`, or for space left unused on purpose |
| `--group-by` | `depth:1` | `depth:N` keeps each folder N levels below the source whole; `depth:inf` separates every file |
| `--order-by` | `name` | `name` (relative path), `mtime` (modification time) or `content-date` (metadata date via ExifTool; modification time without one) |
| `--max-free` | Off; include all | Permit deferring the last units in fill order; limit the unused data budget on every disc with `5` (percent), `500M` or `2G` (decimal units) |

There is no `--dry-run`, `--move`, or `-y`: decline the final confirmation to
leave source and destination unchanged. See [Preparing raw discs](Preparing-raw-discs)
for planning limits, grouping, transfer behavior and complete examples.

## create

```text
bd-archive create -s SOURCE -n NAME -o OUTPUT [options]
```

Prepares disc folders and shows a preview before confirmation. Raw mode is the default.

| Option | Default | Meaning |
| --- | --- | --- |
| `-s`, `--source` | Required | Source directory, including subdirectories |
| `-n`, `--name` | Required | Archive name; see rules below |
| `--description` | Empty | Optional free-text description in each generated README (RAW and DAR) |
| `-o`, `--output` | Required | Persistent output; disc folders go into `discs/` |
| `--iso` | Off | Write ISO images under `images/` instead of disc folders |
| `-m`, `--mode` | `raw` | `raw` or `dar` |
| `-w`, `--workdir` | `<output>/.bd-archive-work/` | Dedicated temporary storage |
| `-D`, `--device` | Auto-detect | Drive for capacity detection |
| `-b`, `--bytes` | Detected from disc | Manual capacity in bytes; no drive needed |
| `-r`, `--redundancy` | Raw: automatic; DAR: `5` | Whole percentage `0`–`100` of the data, or a fixed size per disc (`500M`, `2G`); `0` or `none` disables PAR2 |
| `-y`, `--yes` | Off | Build after the preview without asking |
| `-h`, `--help` | — | Show mode-grouped help |

Names are 1–27 ASCII characters: start with a letter or digit, then use letters,
digits, `.`, `_`, `+` or `-`. Names may not contain `-catalog` or end in
`-gen<N>` with a numeric N. Spaces and umlauts are not accepted. Keep the same
name throughout an incremental chain.

Use `--description` for longer text, including spaces, Unicode and line breaks.
It appears as `DESCRIPTION` below the archive name in each generated README.
There is no application-defined length limit. The description does not change
archive filenames, volume labels or chain identity; omitting it omits the field.
For example:

```bash
bd-archive create -s ./photos -n Photos2026 -o ./archive \
  --description "Family photos and videos from summer 2026"
```


Both modes reject multiple hardlink names within the selected source tree,
including with `--iso`. The check uses filesystem and inode identity, not file
content or the total link count. Links outside the source are irrelevant;
independent copies and reflinks are allowed. DAR auto-deferred paths do not count.

### DAR options

| Option | Default | Meaning |
| --- | --- | --- |
| `-c`, `--compression` | `zstd` | `zstd`, `lzma`, `lz4`, `gzip`, `bzip2`, `none` |
| `-l`, `--level` | DAR's default (`9`) | Compression level forwarded to DAR; zstd 1–22, others 1–9; ignored with `-c none` |
| `--base` | None | Previous catalog slice file for an incremental |
| `--pack-with` | None | Unburned DAR ISO or individual disc folder to include in the new disc 1 |
| `--min-last-disc-fill` | `0` / off | Target fill percentage `0`–`100`; defer newest eligible files using the preview estimate |
| `--ratio` | `1.0` | Estimated compressed output/input ratio |
| `--sample` | None | Sample directory to compress for a measured ratio |

`--ratio` and `--sample` are mutually exclusive. These options require `-m dar`,
except that raw mode tolerates `-c none` and the disabled deferral value `0`.
The old `--raw` flag is not supported. Existing DAR commands must specify
`-m dar`, even if they already use DAR-specific options.

See [Raw data discs](Raw-data-discs), [DAR archives](DAR-archives) and
[Incrementals and packing](Incrementals-and-packing).

## burn

```text
bd-archive burn -i OUTPUT [options]
```

| Option | Default | Meaning |
| --- | --- | --- |
| `-i`, `--input` | Required | Create output directory containing `discs/` or `images/disc_*.iso` |
| `-D`, `--device` | Auto-detect | Burner device |
| `-S`, `--speed` | Drive/tool maximum | Requested speed multiplier, such as `4` |
| `--write-timeout SECONDS` | `180` | Minimum timeout per drive write command; integer 1–86400; longer existing timeouts are preserved |
| `--buffer SIZE` | `512M` | Ring buffer between source and drive: MiB, or a size with `M`/`G` suffix, 1M–64G, rounded up to a power of two; raise it for slow or unreliable source storage such as a NAS with hard disks |
| `--start` | `1` | First disc number to burn; must be within the disc set |
| `--no-verify` | Off | Skip post-burn verification |
| `--verify-device DEVICE\|auto` | Burner | Verify in another drive (tray of the burner stays open, passive wait for a manual insert), or `auto`: watch all drives through the udev database and verify where the disc with the burned volume label appears |
| `--no-close-tray` | Off | Do not close the burner's tray after burning; implied by `--verify-device DEVICE` |
| `--skip-fit-check` | Off | Disable both too-small and oversized-media checks |

`burn` has no `--workdir`. `--verify-device` and `--no-close-tray` are rejected
together with `--no-verify`. See [Burning](Burning) for resume, cancellation and
[verifying in another drive](Burning#verify-in-another-drive).

## verify

```text
bd-archive verify [TARGET]
```

`TARGET` is a device, mounted/copied disc-root directory, or `.iso` file. Omit it
to use the auto-detected drive. There is no `-D` option for this command.

Integrity results are 0 = OK, 1 = REPAIRABLE, 2 = BROKEN. Operational failures
can also return 1; invalid syntax can return 2. Read [Verification](Verification)
for scope and scripting caveats. This command does not repair data.

## extract

```text
bd-archive extract -o OUTPUT [-D DEVICE | -i PATH ...] [-w WORKDIR]
```

| Option | Default | Meaning |
| --- | --- | --- |
| `-o`, `--output` | Required | Empty directory or a previous restore of this chain |
| `-D`, `--device` | Auto-detect if no `-i` | Optical drive |
| `-i`, `--input`, `--iso` | None | Disc folders, ISO files or create output directories; alternative to `-D` |
| `-w`, `--workdir` | `<output>/.bd-archive-work/` | Temporary storage for all collected slices |

Restores DAR only. No `-n` is needed: chain identity comes from the archive
filenames. There is no file-selection or generation-selection flag; provide
the relevant discs/images. Detected unrepaired corruption returns 1 and produces
`corrupted-files.txt` when the extraction loop completes.
See [Restoring](Restoring).
