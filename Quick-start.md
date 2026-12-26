# Quick start

[Install bd-archiver](Installation) first. The examples use `/data/photos` as
source. Replace paths to match your system, keep the source unchanged during
creation. Each create run saves its discs in a new `discs_<date>_<time>` folder
in the output directory, so several runs can share one output.

## Directly readable discs

Insert a blank disc for capacity detection, then prepare the disc files:

```bash
bd-archive create -s /data/photos -n Photos -o /data/archive
```

For a blank, unformatted BD-RE, `create` first asks whether to
[format the disc](Burning#first-use-of-a-bd-re). Enter formats it and continues.
Answer `n` to cancel.

The preview shows the source and three plans, each with the disc's data,
recovery data and estimated size, followed by the disc layout. If the source needs
several discs, `create` asks which of them to build; Enter builds the first one.
Confirm to start, or decline to adjust the options. Creation does not burn
anything. The result is a folder such as `/data/archive/discs_2026-10-11_1530`, named
at the end together with the burn command. `create` then asks whether to remove
the archived files from the source; the default is no.

Check the disc folder before burning:

```bash
bd-archive verify /data/archive/discs_2026-10-11_1530/disc_0001
```

Folder verification needs no loop mount. Add `--iso` to the create command if
you prefer an image, `disc_0001.iso`; verifying that ISO uses udisks2. Burn either output format with:

```bash
bd-archive burn -i /data/archive/discs_2026-10-11_1530
```

Follow the insert-disc prompt. After writing, the drive ejects/reloads the disc
and the tool verifies it. Close a tray manually if the drive cannot do so.

The finished disc contains a `Photos/` folder (named after `-n`). Open or copy
its files using your file manager. See [Raw data discs](Raw-data-discs) for
larger collections, disc labels, attachments, capacity limits and repair.

## An archive across several discs

Choose DAR explicitly:

```bash
bd-archive create -m dar -s /data/photos -n Photos -o /data/photos-gen1
```

DAR defaults to zstd compression and 5% PAR2 recovery. Use `-c none` for an
uncompressed archive, or `-c zstd -l 3` to choose a compression level explicitly.
The initial disc-count preview assumes no size reduction unless you supply
`--sample` or `--ratio`; actual compression still runs.

After creation succeeds, test a restore without burning:

```bash
bd-archive extract -o /data/photos-test-restore \
  -i /data/photos-gen1/discs_2026-10-11_1530
```

Use a new, empty restore directory. This reads the generated disc folders (or optional ISOs), checks their
slices and restores the source directory's contents into the target. Inspect the
restored files; [Verification](Verification) explains how to check recovery files
as well. Budget space for all staged slices plus restored data.

Then burn:

```bash
bd-archive burn -i /data/photos-gen1/discs_2026-10-11_1530 -S 4
```

Keep the local `Photos-gen1-catalog.*.dar` files and their checksum sidecars for
future [incrementals](Incrementals-and-packing). Each disc carries its own
archive README.

## Build without a drive

Give `create` an explicit byte capacity instead of detecting a disc:

```bash
bd-archive create -m dar -s /data/photos -n Photos \
  -o /data/photos-gen1 -b 25025314816
```

This byte count is an example for a particular 25 GB BD-R capacity, not a promise
for every medium. Choose a capacity supported by the discs you will use.
`burn` checks the inserted medium again. See [Storage and layout](Storage-and-layout).

## Later: verify or restore a physical disc

```bash
# Verify the disc in the auto-detected drive.
bd-archive verify

# Restore a DAR archive; follow the disc collection prompts.
bd-archive extract -o /data/photos-restored

# Copy a raw disc with automatic repair.
bd-archive extract -o /data/photos-copy
```

After the first DAR disc, extraction polls for subsequent discs. Press **e** while
waiting when you have supplied all discs and generations you want restored.
See [Restoring](Restoring) before working with incomplete or damaged sets.
