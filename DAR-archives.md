# DAR archives

DAR mode stores a directory as numbered archive slices. Each slice is packaged
in a disc image with checksums and, by default, PAR2 recovery. Use it for data
that needs multiple discs, compression or incremental generations.

```bash
bd-archive create -m dar -s /data/photos -n Photos -o /data/photos-gen1
```

This creates generation 1. `create` scans the source, previews the estimated
disc count and fill, then asks before building. Declining lets you adjust the
command. `-y` skips this confirmation; `--sample` still performs sample
compression before the preview.

Use a fresh output directory and a dedicated workdir. Keep both outside the
source and keep the source stable. Raw mode enforces path separation; DAR mode
does not provide the same overlap/source-change guards.

## Compression and the preview

The default compression algorithm is `zstd`. Supported CLI choices are `zstd`,
`lzma`, `lz4`, `gzip`, `bzip2` and `none`; the installed DAR binary must support
the chosen algorithm.

```bash
# Choose a level explicitly.
bd-archive create -m dar -s /data/photos -n Photos \
  -o /data/photos-gen1 -c zstd -l 3

# No compression.
bd-archive create -m dar -s /data/photos -n Photos \
  -o /data/photos-gen1 -c none
```

These are alternatives, not commands to run successively into the same output.
DAR's documented levels are 1–22 for zstd and 1–9 for the other algorithms,
with a default of 9. The CLI forwards `--level` to DAR; it does not validate the
range itself. A level is ignored when DAR mode uses `-c none`.

The disc-count preview uses an **output/input ratio**. By default it is 1.0,
even when compression is enabled. A preview of ten discs therefore does not
mean compression has already been measured.

Choose one way to improve the estimate:

```bash
# Compress a representative sample directory with the selected algorithm/level.
bd-archive create -m dar -s /data/photos -n Photos \
  -o /data/photos-gen1 -c zstd -l 3 --sample /data/photo-sample

# Use a known ratio: 0.8 means output at 80% of input size.
bd-archive create -m dar -s /data/photos -n Photos \
  -o /data/photos-gen1 --ratio 0.8
```

`--sample` and `--ratio` are mutually exclusive. Small samples below 50 MiB
trigger a warning because archive overhead distorts the measurement. Neither
option changes the actual compression algorithm. With auto-deferral enabled,
the estimate also influences which files are deferred.

## Recovery and sizing

DAR defaults to `-r 5`. Recovery is generated separately for each data slice,
so a damaged disc uses its own recovery files. Use a fixed percentage from
1 through 100, or `-r 0` / `-r none` for SHA-512 only.

Slice sizing reserves space for the catalog, PAR2 and other metadata. Actual
ISO sizes are checked against the selected byte capacity after building. The
preview remains an estimate; a larger-than-estimated catalog can make a build
fail its final fit check. See [Storage and layout](Storage-and-layout).

## What creation leaves behind

The output contains `images/disc_0001.iso`, `disc_0002.iso`, and so on, plus an
isolated `Photos-gen1-catalog.*.dar` and SHA-512 sidecars. The isolated catalog
also goes on disc 1. DAR's last slice contains the embedded master catalog.

Keep all catalog slices and their sidecars in your regular backup. A catalog
is useful for [incrementals](Incrementals-and-packing), but cannot replace the
discs containing file data. Keep the numbered ISO names intact for `burn`.

Creation has no resume option. If it fails after writing some ISOs, do not
assume the output is a complete set; inspect the failure and retry in a fresh
output/workdir. Only proceed to [Burning](Burning) after creation succeeds.

## Archive names

Names are 1–27 characters, begin with an ASCII letter or digit, and otherwise
use only letters, digits, `.`, `_`, `+` and `-`. They may not contain `-catalog`
or end with `-gen` followed by digits. These rules also apply to raw mode.

For incrementals, keep exactly the same name for every generation. Use different
names for unrelated chains, and do not rename DAR files to change identity.
Long names can be shortened in volume labels while staying intact in filenames.

Next: [Incrementals and packing](Incrementals-and-packing) · [Restoring](Restoring)
