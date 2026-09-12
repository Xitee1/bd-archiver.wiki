# bd-archiver documentation

bd-archiver turns a directory into Blu-ray data discs. The command is
`bd-archive`. Creation and burning are separate: first build the ISO images,
then write those images to discs and check the result.

## Choose a format

| | Raw data disc | DAR archive |
| --- | --- | --- |
| Best for | Files you want to open directly, such as photos, music or videos | Larger backups and incremental archive chains |
| Disc count | Exactly one | One or more |
| Compression | None | zstd by default; other algorithms or none |
| Recovery default | Use remaining space for PAR2 | 5% PAR2 per slice |
| Access | Open or copy the source folder from the disc | Restore with `bd-archive extract` |
| Command | `create` or `create -m raw` | `create -m dar` |

Both modes write SHA-512 checksums. PAR2 adds recovery information that can
repair some damaged data; checksums alone only detect damage. Use `-r 0` or
`-r none` to omit PAR2.

These are **data discs**. Raw mode does not author a Blu-ray Video title:
standalone players must support data discs and the files' formats.

## Start here

1. [Install the tools](Installation).
2. Follow the [quick start](Quick-start) to build, check and burn an image.
3. Read [Raw data discs](Raw-data-discs) or [DAR archives](DAR-archives) for your chosen format.
4. Plan enough disk space using [Storage and layout](Storage-and-layout).

## Guides

| Task | Guide |
| --- | --- |
| Add changed files to an existing DAR archive | [Incrementals and packing](Incrementals-and-packing) |
| Burn images or resume a disc set | [Burning](Burning) |
| Check a disc, ISO or copied disc directory | [Verification](Verification) |
| Restore DAR data, including damaged or incomplete sets | [Restoring](Restoring) |
| Look up flags and defaults | [CLI reference](CLI-reference) |
| Run in a container | [Docker](Docker) |
| Resolve common failures | [Troubleshooting](Troubleshooting) |
| Work on the Python package | [Development](Development) |

## A few terms

- **ISO image:** the file that will be written to a disc.
- **Slice:** one numbered piece of a DAR archive, sized for a disc together with its metadata and recovery data.
- **Catalog:** DAR's index of an archive. An isolated catalog is saved separately for future incrementals and recovery; it does not contain the archived file contents.
- **Generation:** a full archive (generation 1) or a later incremental.
- **Chain:** a full archive and its successive incrementals, identified by the same archive name (`-n`).

The guides describe the current source checkout. A container image or older
installation can differ; inspect `bd-archive --version` and the command's
`--help` when following examples.

[Source repository](https://github.com/Xitee1/bd-archiver)
