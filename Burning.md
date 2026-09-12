# Burning

`burn` writes the ISO files from a successful `create` run and verifies each
finished disc. It works for raw and DAR images.

```bash
bd-archive burn -i /data/photos-gen1 -D /dev/sr0 -S 4
```

`-i` is the **create output directory**, which contains `images/`. Do not pass
an individual ISO or the `images/` directory itself. Images must retain their
contiguous names `disc_0001.iso`, `disc_0002.iso`, and so on.

`-D` is optional with drive auto-detection. `-S 4` requests a 4× speed; omitting
it leaves speed selection to the drive/tool. Actual speed depends on hardware
and media.

## What happens for each disc

1. Insert the requested blank disc and confirm the prompt.
2. The tool compares its detected capacity with the image size.
3. `growisofs` writes the existing ISO bytes to the disc.
4. The tray ejects; the tool attempts to close it and waits for the disc to return.
5. The disc is mounted and verified. Only an **OK** result completes this step.
6. The verified disc is ejected and the next one is requested.

Slim drives may require you to push the tray in. Waiting for the disc to return
has no hard timeout. Once the disc is ready, mounting is retried for up to
60 seconds; persistent failures offer an interactive retry.

## Capacity checks

A medium smaller than the current ISO is rejected. For sets with more than one
image, a medium more than 5% larger than the set's largest image is also rejected
to avoid wasting a larger media class. A partly filled last image still uses the
largest image as its comparison point.

Single-image sets allow unused capacity. `--skip-fit-check` disables **both**
checks. If capacity cannot be detected, the current code warns and proceeds
without a fit check, so do not treat the check as a guarantee in that case.

Use blank, unformatted BD-R media for the intended capacity model. The burner
passes `-use-the-force-luke=spare=none`; sizing assumes it will not reserve a new
Outer Spare Area. Previously formatted BD-R media may not match that assumption.
See [Storage and layout](Storage-and-layout).

## Resume a set

After three discs have finished successfully, continue with disc 4:

```bash
bd-archive burn -i /data/photos-gen1 --start 4
```

`--start` counts images starting at 1. It is not an automatic burn-history lookup.
Keep the complete image set in place so numbering and capacity-class detection
remain consistent. The tool prints resume hints when interrupted.

For a planned break, let the current disc finish burning and verifying, then
cancel at the next insert-disc prompt. During the actual burn, the first Ctrl+C
only warns; a second within five seconds aborts `growisofs` and can leave an
unusable disc. Outside the burn, Ctrl+C cancels normally.

## Verification failures

A freshly burned disc must verify as OK. Repairable damage is still a failed
post-burn check: cancel the retry loop with `q` and burn that image on fresh
media using `--start N`. Reinsert and retry first if mounting or loading was the
problem.

`--no-verify` skips the check entirely; it is not an option to accept a known
repairable disc as verified. Verification needs `par2` when recovery indices
are present, or uses Python SHA-512 when they are absent.

## After burning

Keep images until burning and verification are complete and you have checked
your restore workflow. Keep DAR catalogs and checksum sidecars in your regular
backup for future incrementals.

The current command prints a broad `rm -rf <output>` cleanup suggestion. That
would also remove local catalogs. Review the output's contents before any
cleanup; burning itself does not delete the images or catalogs.

See also: [Verification](Verification) · [Troubleshooting](Troubleshooting)
