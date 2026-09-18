# Preparing raw discs

`prepare` divides an incoming collection into ordinary, disc-sized source folders
for raw creation. It plans the complete collection together, shows packing and
chronology alternatives, and moves the selected files only after a final
`y/N` confirmation. It does not burn, create recovery data, save a plan, or
maintain a processing history.

## Workflow

```bash
bd-archive prepare -s /data/incoming -o /data/prepared -n Streams \
  --group-by depth:2 --max-last-free 5 -b 25025314816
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
each separately, using the same capacity and redundancy chosen for preparation:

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

| `--group-by` | Unit |
| --- | --- |
| `top-level` (default) | Each direct subfolder, recursively; each loose root file separately |
| `files` | Each file separately, including files in nested folders |
| `depth:2` (or another positive depth) | Each folder at that depth, recursively; shallower files separately |

Empty leaf directories are preserved as units when they are not already inside
another unit. Folder dates use the newest contained file mtime; file dates use
their own mtime. An entirely empty directory tree uses its directory mtimes.
Directory mtimes otherwise do not override file dates. Equal dates are ordered
by relative path.

Units are never split silently. If one cannot fit including overhead and the
chosen recovery setting, choose finer grouping, larger media, or a different
recovery setting. `files` can separate videos and their external subtitles or
other companion files. Preparation does not infer relationships from extensions,
read media-specific dates, contact services, or change application metadata.
Symbolic links, special files, line-break filenames and repeated hardlink names
inside the source are rejected, as in raw creation.

## Full collections and continuing sessions

Without `--max-last-free`, every unit is included. The main proposal seeks fewer
discs, then a better chronology at that disc count. Alternatives can use an
additional disc to reduce overlap. Free space can be distributed across discs;
equal fill is not the objective.

With `--max-last-free`, the newest units may stay in the incoming source:

```text
--max-last-free 5       at most 5 percent of the last disc's data budget unused
--max-last-free 500M    at most 500 decimal MB unused
--max-last-free 2G      at most 2 decimal GB unused
```

Percentages may be 0–100, and decimal values such as `1.5G` are accepted. This
limit applies only to the last disc in chronological disc order, not every disc
or average set utilization. It is checked before automatic recovery fills spare
space. Fixed recovery, checksums, filesystem overhead and safety reservations
are accounted for in the available data budget. If no proposal qualifies, no
files are moved. Deferral always leaves a newest suffix, never arbitrary old
large items selected out in favor of newer small ones.

The preview compares disc count, included/deferred bytes, affected units and
maximum time overlap. It can offer less included data for better chronology, or
one fewer disc with more data deferred. A fixed blended chronology score weighs
the affected-unit share (50%), average normalized time overlap (25%), and squared
worst normalized overlap (25%). There are no chronology-weight or shift knobs.

Planning is a deterministic bounded heuristic, not an exhaustive optimizer.
It compares chronological, age-first best-fit and size-first best-fit packing,
plus bounded boundary moves/swaps. All chronological prefix lengths are searched
for up to 64 units; larger backlogs use sampled cutoffs, recent cutoffs and
chronological disc boundaries. Conservative search weights and finite search
can leave opportunities unused. Offered groups are measured separately with
`mkisofs` before any move; optimistic estimates are refined without splitting
units. At most three alternatives accompany the main proposal.

Select a proposal, review its per-disc paths/date ranges and deferred paths,
then answer the final confirmation. `n` or Enter exits without source/output
changes. There is no `--dry-run`, `--move`, or `-y` bypass: the normal interactive
invocation is also the preview.

## Space, recovery and source changes

Preparation needs `mkisofs`; it also needs `dvd+rw-mediainfo` without `-b`.
It uses metadata and temporary sparse stand-ins, without hashing the payload
during planning or generating PAR2. Sparse files require a temporary filesystem
that supports their sizes; `TMPDIR` controls Python's temporary location.

Use the same `-r` for preparation and creation: omitted means automatic,
`-r 5` reserves fixed 5% recovery, and `-r none` disables it. Automatic planning
reserves at least one recovery block, then creation uses remaining room for
more recovery. The one-set-per-disc PAR2 layout permits at most 32,768 nonempty
files per disc; a unit exceeding that bound must be regrouped or use no recovery.
Discs with only empty contents require `-r none`.

Fixed recovery uses explicit block sizing shared with raw creation, including
packet and file-block rounding. Sparse filesystem measurements reserve checksum
text, recovery, one 32-KiB README allowance and the 1-MiB end margin, with write
size rounded to 32 KiB. Later changes to recovery, description or contents may
change what fits; `create` always performs its final size checks.

A quick, silent destination-space check uses existing file sizes before moving
and is repeated after confirmation. Same-filesystem renames do not require a
second payload allocation. Cross-filesystem units require space for their
copies; insufficient space is reported before the first move. Free space is
not reserved, and concurrent allocation or filesystem metadata can still cause
an I/O error.

Same-filesystem moves use exclusive renames. Cross-filesystem moves copy to a
temporary location, verify contents, persist the copy, and publish it before
removing unchanged originals. Existing targets are never overwritten.
Permissions and mtimes are retained. An EXDEV result between separate mounts
also uses the copy path, even when device IDs match; space is checked again for
that unit.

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
