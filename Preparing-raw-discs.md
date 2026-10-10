# Preparing raw discs

`prepare` divides an incoming collection into ordinary, disc-sized source folders
for raw creation. It plans the complete collection together, shows an
efficient, a balanced and an ordered plan, and moves the selected files only after a final
`y/N` confirmation. It does not burn, create recovery data, save a plan, or
maintain a processing history.

## Workflow

```bash
bd-archive prepare -s /data/incoming -o /data/prepared -n Streams \
  --group-by depth:2 --order-by content-date --max-free 5 -b 25025314816
```

The capacity is an example; use the writable byte count for your media. Omit
`-b` to detect capacity from an inserted disc, optionally using `-D /dev/sr0`.
Source and destination must be separate trees; the destination must be new or
empty. Both locations need write permission because preparation moves files.

The result contains only ordinary source folders, without a manifest or saved
plan:

```text
prepared/
├── disc_0001/...
└── disc_0002/...
```

Each folder preserves paths relative to the incoming source. Create and burn
each separately, using the same capacity chosen for preparation. Without `-r`,
creation fills the space that preparation reserved with recovery data:

```bash
bd-archive create -s /data/prepared/disc_0001 -n Streams-0001 \
  -o /data/created/disc_0001 -b 25025314816
bd-archive burn -i /data/created/disc_0001
```

Repeat for the other source folders. `prepare` prints complete follow-up
commands for every disc. `-n` only names these suggested commands (default:
`Prepared`); it does not create a state file. Long names are shortened to leave
room for the numbered suffix. On disc, raw creation retains its source folder
name, such as `disc_0001/`, with checksums and recovery beside it.

Do not pass the whole preparation output as one raw source or directly to
`burn`: it is a collection of separate sources, not a burn-ready disc set.
`create` still prepares exactly one raw disc per invocation and does not move
its source. Its normal `discs/manifest.json` describes finished burn contents;
that manifest is separate from the stateless preparation workflow.

## Choose indivisible units

`--group-by` decides what stays together on one disc. A unit is never split
across discs, and relative paths are preserved.

| `--group-by` | Unit |
| --- | --- |
| `depth:1` (default) | Each direct subfolder of the source, kept whole with everything inside; each file directly in the source separately |
| `depth:2` (or another depth) | Each folder two levels below the source, kept whole; each file above that level separately |
| `depth:inf` | Unlimited depth: each single file separately; folders are not kept together |

For a layout such as `channel/video/files`, `depth:1` keeps each channel
together, `depth:2` keeps each video with its companion files, and `depth:inf`
lets companion files land on different discs. `depth:inf` behaves like
`depth:N` with `N` beyond the deepest level of the source.

Empty leaf directories are preserved as units when they are not already inside
another unit. An entirely empty directory tree uses its newest directory mtime.
Directory mtimes otherwise do not override file dates. Equal unit dates are
ordered by relative path.

Units are never split silently. If one cannot fit including overhead and the
reserve, choose finer grouping, larger media or a smaller reserve.
`depth:inf` can separate videos and their external subtitles or
other companion files. Preparation does not infer companion relationships from
extensions, contact services, or change application metadata.
Symbolic links, special files, line-break filenames and repeated hardlink names
inside the source are rejected, as in raw creation.

## Choose the order

`--order-by` decides the order in which units fill the discs. Disc 1 receives
the first units in this order. A plan may depart from it to save a disc; the
preview's `Order consistency` column reports how closely it follows the order.

| `--order-by` | Order |
| --- | --- |
| `name` (default) | By relative path, sorted case-sensitively |
| `mtime` | By file modification time, oldest first |
| `content-date` | By recording/release date from file metadata, read with ExifTool, oldest first; files without one use their modification time |

With `mtime` and `content-date`, a folder takes the **size-weighted median**
date of its files: sorted by date, the file at which half of the folder's bytes
is reached decides. A file holding more than half of the folder's bytes, such as
a video beside its small companion files, decides alone. At an exact half-weight
tie the earlier date wins; all-zero-byte groups use equal file weights. Several
large files in one folder still yield a single date.

`Order consistency` is a percentage: 100% fills the discs strictly in order;
lower values mean more units out of order or larger departures, measured in
positions for `name` and in time for the date orders. With `content-date`, a
`Metadata` column counts the included files whose date came from content
metadata, so unrecognized metadata shows up as a low count.

## Content dates (`--order-by content-date`)

With `--order-by content-date`, dates are read with **ExifTool**, independently
of the download application. For each file, preparation prefers a recognized recording/original
content date, then a release date, then the file modification time. The preview
counts metadata dates and modification-time fallbacks. Unsupported files, missing
or invalid dates, and files ExifTool cannot parse use modification time; a failed
ExifTool invocation stops preparation before any move.

Recognized fields include:

- Photos: EXIF `DateTimeOriginal` (including its offset/subseconds when available),
  XMP EXIF original dates, XMP Photoshop `DateCreated`, and IPTC `DateCreated`.
- Matroska: `DATE_RECORDED`, then `DATE_RELEASED`, then the common `DATE` tag.
  For example, `DATE=20170504` resolves to 2017-05-04.
- QuickTime/MP4: explicit original dates and Apple's `creationdate` key, followed
  by release/content-date tags. Generic movie/track/media creation times are ignored.
- Audio: ID3 recording and original-release/release dates, and Vorbis `DATE`.

This is a conservative whitelist, not recognition of every date in every format.
Container creation, muxing, encoding and tagging dates are excluded. Tag identity
matters: ExifTool also calls Matroska's numeric `DateUTC` element
`DateTimeOriginal`, but that element dates muxing and is deliberately ignored.
Conflicting tags of equal priority use the earliest valid date. No dates are
inferred from filenames, external JSON sidecars or embedded JSON attachments.

Complete dates such as `20170504`, `2017-05-04` and EXIF date/time strings are
accepted. Incomplete years/months and impossible dates fall back to the next
candidate or modification time. Explicit offsets are normalized to UTC; values
without an offset are interpreted as UTC. Preview dates are displayed in UTC.
Existing filesystem timestamps and embedded metadata are never rewritten.

After a plan is selected, the preview shows a date range per disc.
Ranges cover recognized image/video/audio files within each unit, using their
resolved dates (including modification-time fallbacks); units without recognized
media use all their files. The planner compares **unit medians**, not every
individual media timestamp. Thus 100% order consistency does not guarantee
non-overlapping media ranges: an indivisible folder containing both 2017 and
2024 videos still spans those years. Choose finer grouping if that is undesirable.

Metadata is read in bounded batches without decoding video/audio or extracting
embedded streams. Scanning is read-only and no metadata cache or plan is saved.

## Three plans: efficient, balanced, ordered

The preview always shows the same three plans, one block per strategy:

| Plan | Strategy | Packing |
| --- | --- | --- |
| 1 | `efficient` | Fills discs by size, largest units first; order counts only where it costs no disc |
| 2 | `balanced` | Fills discs in order and backfills remaining gaps with later units that fit |
| 3 | `ordered` | Never reorders: a new disc starts as soon as the next unit does not fit |

Each block lists the packing, discs, included and deferred bytes, three
free-space lines and order consistency. `Free (unused)` is the data budget left
on all discs, not counting the reserve; `Free (reserve)` is the reserve of all
discs; `Free (total)` is their sum, the space `create` can fill with recovery data.
A plan may fall back to a more ordered packing when that needs no extra disc, so
`efficient` never uses more discs than `balanced`, and `balanced` never more
than `ordered`; plans can therefore be identical. Enter selects the first
available plan. The
prompt is skipped when the available plans are identical or
only one strategy produced a plan; a `Selected plan N` header names a chosen
plan, and an `Automatically selected plan` header states why no choice was
needed. The preview then lists one block per
disc with its data, the same three free-space lines for that disc and its name
or date range, followed by the deferred units. `create` fills a disc's
`Free (total)` with recovery data, after any files you add.

## Full collections and continuing sessions

Without `--max-free`, every unit is included and each strategy shows its plan
for the complete collection.

With `--max-free`, the last units in fill order may stay in the incoming source
so that every disc is filled:

```text
--max-free 5       at most 5 percent of each disc's data budget unused
--max-free 500M    at most 500 decimal MB unused on each disc
--max-free 2G      at most 2 decimal GB unused on each disc
```

Percentages may be 0–100, and decimal values such as `1.5G` are accepted. The
limit applies to every disc of a plan, not only the last one. The reserve,
checksums, filesystem overhead and safety reservations are excluded from the
data budget it applies to. Each strategy keeps the longest prefix whose plan meets the limit;
a strategy without such a prefix shows `no plan within the free-space limit`.
`ordered` is affected most, because strict order leaves gaps that no cutoff can
fill. If no strategy qualifies, no files are moved. Deferral always leaves a
suffix in fill order, never arbitrary earlier large items selected out in favor
of later small ones.

Order consistency derives from a fixed blended score that weighs the
affected-unit share (50%), average normalized distance (25%), and squared worst
normalized distance (25%); only a plan without departures reaches 100%. There
are no weight or shift knobs.

Planning is a deterministic bounded heuristic, not an exhaustive optimizer.
`efficient` and `balanced` apply bounded boundary moves/swaps that reduce
disorder without adding a disc. With `--max-free`, plans that meet the limit
are preferred over plans with fewer discs that miss it, and moves/swaps never
turn a plan that meets the limit into one that misses it. `efficient`
additionally searches each cutoff for the most ordered plan whose every disc
meets the limit, fewest discs first: exactly for up to 200 units within 20,000
search steps per cutoff, otherwise the best plan found within those steps. This
finds tight packings, such as three nearly full discs, that size-first packing
misses. All prefix lengths are searched for up to 64
units; larger backlogs use sampled cutoffs, recent cutoffs and sequential disc
boundaries, and at most 64 candidate plans are measured per strategy.
Conservative search weights and finite search can leave opportunities unused.
Offered groups are measured separately with `mkisofs` before any move;
optimistic estimates are refined without splitting units.

Select a plan, review its per-disc sizes, name or date ranges and deferred paths,
then answer the final confirmation. `n` or Enter exits without source/output
changes. There is no `--dry-run`, `--move`, or `-y` bypass: the normal interactive
invocation is also the preview.

## Space, recovery and source changes

Preparation needs `mkisofs`, `exiftool` with `--order-by content-date`, and
`dvd+rw-mediainfo` without `-b`. See [Installation](Installation) for package names.
It uses metadata and temporary sparse stand-ins, without hashing the payload
during planning or generating PAR2. Sparse files require a temporary filesystem
that supports their sizes; `TMPDIR` controls Python's temporary location.

`prepare` creates no recovery data. Its `-r`/`--reserve` option keeps part of
every disc free, by default 5% of the capacity; for example `-r 50M`, `-r 2`
(percent) or `-r 0` to pack discs completely. The reserve serves three purposes:

- Raw `create` without `-r` fills whatever stays free with PAR2 recovery data,
  so the reserve decides the redundancy of the finished disc. A completely
  packed disc gets almost no recovery data.
- Files you add to the prepared folders before `create` use part of the
  reserve first; the recovery data takes what remains.
- Space you want to leave unused on the physical disc on purpose, together
  with a fixed `-r` or `-r none` at `create`.

Planning, the free-space limit and `Free (unused)` exclude the reserve;
`Free (total)` includes it, and the printed `create` commands keep the full
capacity. Passing a fixed `-r` to `create` is still possible, but
preparation no longer guarantees that it fits; `create` checks the final size,
and a larger reserve makes room.

Sparse filesystem measurements reserve checksum text, the PAR2 index with one
recovery block, one 32-KiB README allowance and the 1-MiB end margin, with write
size rounded to 32 KiB. The one-set-per-disc PAR2 layout permits at most 32,768
nonempty files per disc; a unit exceeding that bound must be regrouped. Empty
files and directories are planned together with non-empty data; a source
containing only empty files yields `create` commands with `-r none`. Later
changes to description or contents may change what fits; `create` always
performs its final size checks.

A quick, silent destination-space check uses existing file sizes before moving
and is repeated after confirmation. Same-filesystem renames do not require a
second payload allocation. Cross-filesystem units require space for their
copies; insufficient space is reported before the first move. Free space is
not reserved, and concurrent allocation or filesystem metadata can still cause
an I/O error.

Same-filesystem moves use exclusive renames (`RENAME_NOREPLACE`). Filesystems
without rename flag support, such as NFS, reject the flag with EINVAL; those
moves then use a plain rename after checking that the target does not exist.
Cross-filesystem moves copy to a temporary location, verify contents, persist
the copy, and publish it before removing unchanged originals. Existing targets
are never overwritten. Permissions and mtimes are retained. An EXDEV result
between separate mounts also uses the copy path, even when device IDs match;
space is checked again for that unit.

Keep selected units unchanged during preparation. They are rechecked after
the prompt and before moving; cross-filesystem copies are checked again before
source removal. New independent units arriving after the scan remain in the
incoming source for a future invocation. Active application databases/download
management remain the responsibility of the caller.

There is no persistent journal or automatic resume. After interruption, earlier
moves remain completed, while later units remain in the source; a copy interrupted
after publication can exist at both locations. A nonempty destination is rejected
on a fresh invocation. Inspect and reconcile partial output before creating discs
or running preparation again. Temporary files are cleaned on handled failures;
abrupt process/power loss can leave temporary files. Preparation never claims a
partial run is a completed burn-ready archive.

Next: [Raw data discs](Raw-data-discs) · [CLI reference](CLI-reference).
