# retsina-mev-module

The Retsina MEV module, for validators built from
[rino-jito](https://github.com/RetsinaSoftware/rino-jito) or [rino-agave](https://github.com/RetsinaSoftware/rino-agave).

**This module is proprietary and is distributed as a binary only.** Its source
is not published, and this repository contains documentation, not code. The
binary is attached to the releases of this repository. The module is not
covered by the open-source licenses of [rino-jito](https://github.com/RetsinaSoftware/rino-jito),
[rino-agave](https://github.com/RetsinaSoftware/rino-agave) and [mev-runner](https://github.com/RetsinaSoftware/mev-runner). The
terms of use are provided separately by its publisher. Nothing in this
repository grants a license.

The module has a version of its own. A new module release does not need a new
release of the runner or of the validator.

## Release v1.0.0

| | |
| --- | --- |
| Asset | `libretsina_mev_module-v1.0.0-x86_64-linux-gnu.so` |
| Checksums | `SHA256SUMS` |
| Target | x86-64-v2 Linux with glibc 2.34 or later and `libgcc_s.so.1`, for example Ubuntu 22.04 or later. `libstdc++` is linked statically |
| Module ABI of the module | `1.1` |
| Loaded by | `mev-runner` from [mev-runner](https://github.com/RetsinaSoftware/mev-runner) `v1.0.0`, module ABI `1.2` |
| Validators | [rino-jito](https://github.com/RetsinaSoftware/rino-jito) `v4.5.2` and [rino-agave](https://github.com/RetsinaSoftware/rino-agave/tree/v4.5.2) `v4.5.2`, control protocol `1.6` |

## What it does

The module looks for arbitrage after swaps. While the validator leads a slot,
for a single triggering transaction the module compares the eligible routes by
estimated net profit and selects at most one to build. Separate triggers stay
independent. Inclusion, the position in the block and a profit are not
guaranteed.

This build is able to send once it is given a key and sending is switched on.
The installation guide does neither.

## First install

Follow the [installation guide](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md). It uses
one archive, an asset of the
[mev-runner `v1.0.0` release](https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0),
which holds the runner source and this module file, byte for byte. The guide
gives the runner an account of its own that cannot log in, and starts the
module without a key and with sending switched off.

## Verify a download from this repository

Download the module and `SHA256SUMS` from the same release. Then run this
in the directory that holds both.

```bash
sha256sum --check --strict SHA256SUMS
```

Do not use a file that fails this check. To replace an installed module, and
to go back to the previous one, follow "Update the module" and "Roll back the
module" in the installation guide.

## Compatibility

- The runner loads a module whose ABI major equals its own and whose ABI minor
  is not higher, and exits with code 4 otherwise. Use `mev-runner`
  `v1.0.0`, or a later runner release with the same module ABI major.
- On `rino-jito` a validator with the MEV feed on does not run BAM. The
  two exclude each other. `rino-agave` has no BAM.

## Security

A module sees the whole feed it subscribes to, including transactions executed
as leader before the block is public, and can reach whatever the runner's user
can. Run the runner as a user of its own, and load only a file whose digest you
checked.
