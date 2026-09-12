# Verification

`verify` checks readable disc contents without repairing or changing the
payload. It supports raw and DAR layouts, including packed and legacy discs.

```bash
# Disc in the auto-detected drive.
bd-archive verify

# A specific drive, mounted disc root, or ISO image.
bd-archive verify /dev/sr0
bd-archive verify /mnt/disc
bd-archive verify /data/photos-gen1/images/disc_0001.iso
```

For a copied disc, pass the copied **disc root**, including hidden format markers
and metadata. For an ISO, pass the image file; a create output directory is not
expanded into its images by `verify`. That expansion belongs to `extract -i`.

## How checks are selected

PAR2 is preferred when present. It checks the data described by its index and
the recovery packets, without a second full SHA-512 read. A PAR2 failure does
not fall back to SHA-512 to hide damaged recovery information.

Without PAR2:

- Raw discs use their SHA-512 manifest and require it to cover all payload files.
- DAR slices and unprotected catalogs use sibling `.sha512` files.
- Packed discs can mix PAR2-protected archives with checksum-only archives.

Missing, empty or malformed manifests, missing payload, hash mismatches and a
directory with nothing verifiable fail verification. Python performs SHA-512
checks; the external `sha512sum` program is not needed for `bd-archive verify`.

### Limits of a successful check

PAR2 verifies its recorded files, not every possible object on a disc. Raw PAR2
protects non-empty file contents, not empty files, directories or filesystem
metadata. To additionally check all raw manifest entries, run from the disc root:

```bash
sha512sum -c checksums.sha512
```

In current DAR creation, PAR2 is generated for data slices, not the isolated
catalog. The verifier skips a separate catalog SHA-512 pass for a generation
that has PAR2 indices in the same folder. To explicitly check a catalog sidecar,
change into its archive folder and use `sha512sum -c` on that sidecar.
`extract` separately checks collected isolated catalogs before using them.

An OK result means the checks performed passed. It does not prove that you have
all discs or all generations of an archive, and it does not replace a trial
restore. `extract -i` checks staged slices but only fetches PAR2 when they fail;
use `verify` as well to inspect recovery data before burning.

## Exit codes

| Code | Meaning after an integrity check |
| --- | --- |
| `0` | OK: checked data is intact |
| `1` | REPAIRABLE: PAR2 reports damage that can be repaired |
| `2` | BROKEN: damage cannot be repaired with available recovery, or verification is missing/invalid |

Operational failures such as a nonexistent path, missing dependency or mount
failure also exit with **1**. Read the diagnostic output before treating code 1
as proof that repair is possible. Ctrl+C/EOF cancellation through the top-level
handler exits with 130; invalid CLI syntax uses argparse's exit code 2.

## Check all images

This shell loop stops at the first non-OK result:

```bash
for iso in /data/photos-gen1/images/disc_*.iso; do
  bd-archive verify "$iso" || break
done
```

ISO checks require working udisks2, D-Bus and mount permissions. Each image is
loop-mounted read-only and detached afterwards. On a physical disc, the tool
tries a normal mount, then udisks2 when available.

For damage, follow [Raw disc repair](Raw-data-discs) or [DAR restoration](Restoring).
