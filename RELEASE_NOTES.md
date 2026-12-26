# retsina-mev-module v1.0.0

Release `v1.0.0` of the Retsina MEV module. The module is proprietary
and its source is not published. Its terms of use are provided separately by
its publisher.

| | |
| --- | --- |
| Asset | `libretsina_mev_module-v1.0.0-x86_64-linux-gnu.so` |
| Checksums | `SHA256SUMS` |
| Target | x86-64-v2 Linux with glibc 2.34 or later and `libgcc_s.so.1`, for example Ubuntu 22.04 or later. `libstdc++` is linked statically |
| Module ABI of the module | `1.1` |
| Runner | [mev-runner](https://github.com/RetsinaSoftware/mev-runner) `v1.0.0`, module ABI `1.2` |
| Validators | [rino-jito](https://github.com/RetsinaSoftware/rino-jito) `v4.5.2` and [rino-agave](https://github.com/RetsinaSoftware/rino-agave/tree/v4.5.2) `v4.5.2`, control protocol `1.6` |

For a first installation follow the
[installation guide](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md). Its archive, an
asset of the
[mev-runner `v1.0.0` release](https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0),
holds this module file, byte for byte.

Check a download from this release with `sha256sum --check --strict SHA256SUMS`, and pass
the module's digest to the runner as `--module-sha256`.

While the validator leads a slot, for a single triggering transaction the
module compares the eligible routes by estimated net profit and selects at
most one to build. Separate triggers stay independent. Inclusion, the position
in the block and a profit are not guaranteed.

The module has a version of its own. This release does not need a new release
of the runner or of the validator.
