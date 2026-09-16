# AVR inventory

Firmware files are grouped by lock family in `edh`, `mtk`, and `wl`. Clex Private files are stored directly in each family folder. Clex Prime files are stored under `clex-prime`, with NFC examples in a separate subfolder.

`MANIFEST.tsv` records firmware and hardware metadata, release status, byte count, SHA-256, and container checks for all 56 files. `SHA256SUMS` covers the same inventory. Repository presence alone does not establish production approval.

Six preexisting 2.9.13 builds dated 2025-07-25 or 2025-08-05 are marked `withdrawn`, following removal commit `84dc197`. The three 2025-07-25 containers do not produce UTF-8 text after decryption; they are retained as historical artifacts.

Verify file integrity from this folder:

```sh
shasum -a 256 -c SHA256SUMS
```
