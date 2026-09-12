# Storage and layout

Plan output storage and temporary storage separately. `-o` is the persistent
output; `-w` selects working storage. By default, work lives under
`<output>/.bd-archive-work/` on the same filesystem.

## Space needed

| Operation | Persistent output | Temporary storage |
| --- | --- | --- |
| Raw creation | One ISO containing payload, recovery and metadata | Recovery files, checksums and metadata; no extra source-payload copy |
| DAR creation | All ISOs, plus isolated catalog and sidecars | All DAR slices and recovery files are created before ISO assembly starts |
| DAR restoration | Restored source contents and chain marker, plus a corruption report when needed | All collected slices and catalogs; PAR2 is fetched temporarily for damaged slices |

During DAR ISO assembly, each slice and its recovery files are removed from
scratch after its ISO is built. If output and scratch share a filesystem, budget
roughly the complete archive plus recovery, **plus one image under construction**,
catalogs and a margin. If they are separate filesystems, each must accommodate
its own peak: the complete temporary archive on the work filesystem and the
complete final image set on the output filesystem.

Packing adds the old archive contents to the combined image while the original
ISO remains stored. Account for both. Compression ratios are estimates, so
leave room for the actual result.

During extraction, all slices remain in staging while files are restored. Space
must cover staged data plus the restored tree (including any larger intermediate
generation state), repair files and overhead. A single-disc-sized workdir is
insufficient for a multi-disc restore.

A tmpfs workdir reduces disk writes only if it has enough available capacity.
There is no automatic spillover to another directory when `-w` fills. tmpfs may
use swap; `-o` still determines where the final ISO/restored files are written.

## Workdir lifecycle

Use a dedicated workdir per operation, not a folder containing unrelated data.
DAR creation owns `<workdir>/tmp/` and removes that tree after successful creation.
Raw creation uses uniquely named temporary subdirectories.

The default hidden workdir is cleaned after completed creation or extraction.
Completed extraction also cleans it when it reports unrepaired corruption;
earlier fatal failures can leave scratch behind. Custom extraction workdirs
retain slices. Custom creation workdirs remain, but their generated scratch is
cleaned on success.

## Capacity and estimates

`create` detects writable bytes using `dvd+rw-mediainfo`, or uses `-b BYTES`.
The detector reads positive `Free Blocks`, falling back to `Track Size`, and
multiplies the reported count by 2048. Disc marketing capacity in GB and displayed
GiB are different units; pass a byte count to `-b`.

DAR sizing subtracts a 1 MiB end margin, estimated catalog size and a 4 MiB
PAR2/miscellaneous allowance, then accounts for recovery percentage and rounds
slices down to whole MiB. That allowance is retained even with recovery disabled.
Raw automatic sizing uses `mkisofs -print-size` with recovery placeholders and
a 1 MiB margin. Both modes check the actual ISO size against the chosen capacity.

Burning uses `spare=none` to avoid a new spare-area reservation on blank,
unformatted BD-R media. Detection does not walk format-capacity descriptors;
do not assume identical capacity for previously formatted media. `burn` checks
the inserted disc independently, subject to the exceptions on [Burning](Burning).

## Output on disk

Raw output:

```text
media-disc/
└── images/
    └── disc_0001.iso
```

DAR output (example with two discs):

```text
photos-gen1/
├── images/
│   ├── disc_0001.iso
│   └── disc_0002.iso
├── Photos-gen1-catalog.0001.dar
└── Photos-gen1-catalog.0001.dar.sha512
```

Keep numbered image filenames unchanged. `burn` uses the output's `images/`
folder and does not read a separate manifest connecting it to `create`.
Keep all catalog slices if more than one is present.

## Files on a raw disc

For source `/data/media`:

```text
/
├── media/
│   └── ... original files and directories ...
├── README.txt
├── checksums.sha512
├── recovery.par2
├── recovery.vol....par2
└── .bd-archive-raw-v2
```

Recovery files are omitted with `-r 0`. Checksums and PAR2 record paths relative
to the disc root, including `media/`. The marker identifies the layout for the
verifier. Older raw discs use `.bd-archive/raw-v1` and keep metadata under
`.bd-archive/`; verification supports both layouts.

## Files on a DAR disc

Example for generation 1, disc 1, with recovery:

```text
/
└── Photos-gen1/
    ├── Photos-gen1.0001.dar
    ├── Photos-gen1.0001.dar.sha512
    ├── Photos-gen1.0001.dar.par2
    ├── Photos-gen1.0001.dar.vol....par2
    ├── Photos-gen1-catalog.0001.dar
    ├── Photos-gen1-catalog.0001.dar.sha512
    └── README.txt
```

Later discs carry their corresponding slice, sidecar, recovery files and README.
The isolated catalog goes on disc 1 only; the embedded master catalog is in the
last data slice. In a one-disc archive, both copies are on the same disc.

A packed disc contains a folder for each archive/generation. Labels look like
`Photos_G01_0001`, with a trailing `+` on a packed disc. Labels fit the 32-byte
ISO9660 limit, so the name portion may be shortened. DAR filenames keep the full
name and determine chain/generation identity during restoration.

Both modes create UDF + ISO9660 images; raw mode also enables Rock Ridge.
Legacy flat DAR layouts and filenames without `-gen<N>` remain readable; the
latter are interpreted as generation 1.
