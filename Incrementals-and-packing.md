# Incrementals and packing

These features require `create -m dar`. Start with a [full DAR archive](DAR-archives).

## Add an incremental generation

A chain consists of a full archive (generation 1) and later generations recording
changes since their predecessor. Keep the same archive name (`-n`) and point
`--base` at the previous generation's isolated catalog:

```bash
bd-archive create -m dar -s /data/photos -n Photos \
  -o /data/photos-gen2 \
  --base /data/photos-gen1/Photos-gen1-catalog.0001.dar
```

Use the current, complete source tree. This is a comparison against the previous
state, not simply an upload of a separate folder of additions: files absent from
the new source can be recorded as deleted.

DAR stores new/changed file data and records changes to the archive state. The
new generation gets its own images and catalog. To make generation 3, reference
the generation 2 catalog and use a new output directory. Burn each generation
with its usual `burn -i` command.

The name embedded in the base catalog filename must match `-n`, or creation
refuses to proceed. The new generation number is the base generation plus one.
A legacy catalog without `-gen<N>` is treated as generation 1.

**Keep every generation needed for restoration.** The latest incremental is
not a standalone backup. An isolated catalog is an index, not a copy of unchanged
files. A complete restore normally needs generation 1 and all subsequent
generations through the desired state.

The incremental size preview uses catalog paths and file modification times as
a heuristic. DAR makes the actual archival decisions; the preview is not an
exact byte count of the delta.

## Defer new files to avoid a nearly empty last disc

```bash
bd-archive create -m dar -s /data/photos -n Photos \
  -o /data/photos-gen2 \
  --base /data/photos-gen1/Photos-gen1-catalog.0001.dar \
  --min-last-disc-fill 50
```

This tries to reach a **projected** last-disc fill of at least 50% by excluding
newest files from this generation. It does not change files in the source.

With `--base`, only paths absent from the base catalog are candidates. Files
already known to the chain are not deferred merely because their timestamps
changed. Without `--base`, all source files are candidates, and deferred files
have no copy in this new archive until you include them in a later run.

The preview shows the deferred count, total size, oldest deferred timestamp and
a few paths. Read it before confirming. Keep deferred files in the source and
archive them in a later generation; no automatic later run is scheduled.

The threshold is a target, not a guarantee. If candidates run out, creation can
continue below the target with a warning. If deferring them would leave zero
estimated data bytes, it stops. A value of 0 disables deferral; values above 100
are invalid. Compression estimates also affect this selection.

## Pack an unburned leftover ISO with the next archive

Suppose the previous set's last image, `disc_0003.iso`, uses only part of a disc
and has **not** been burned. A new archive can share that space:

```bash
bd-archive create -m dar -s /data/videos -n Videos \
  -o /data/videos-gen1 \
  --pack-with /data/photos-gen1/images/disc_0003.iso
```

The old ISO is mounted read-only for inspection and again while building the
combined image. Its archive files share the new `images/disc_0001.iso` with the
new archive's first slice. That first slice is smaller; later slices use the
normal budget. The combined image's label ends with `+`.

The old ISO must contain DAR slices and leave room for a new first slice plus
metadata. It cannot contain the exact name/generation being created. This is
packing existing image contents into a new ISO; it does not append to a burned
disc. The old ISO remains unchanged.

The combined image **replaces the old image in the burn plan**. Once you use it,
do not also burn the superseded original. `burn` has no knowledge of this
relationship: rerunning the old set's burn command would still discover that
old image. Keep a record of which combined disc replaces it.

The combined ISO needs space for both archives' contents. Loop mounting avoids
an extra temporary copy of the old payload, but the final new image still
contains it. Keep the original available until the combined image/disc has been
verified.

Packing also works between generations of the same chain: combine `--base`
with `--pack-with`, keeping the chain name. During restoration, both generations
on the shared disc are collected. For separate chains, `extract` offers a chain
picker and ignores the others. `verify` checks the discovered recovery/checksum
sets across the disc.

Older flat DAR discs are repackaged into archive folders. You can repeat packing
with a later leftover image.

Next: [Burning](Burning) · [Restoring a chain](Restoring)
