# Lean checkpoint: verified supporting lemmas only

The entry point [PlatypusPrivateCheckpoint.lean](PlatypusPrivateCheckpoint.lean) collects principal verified lemmas. Its filename refers to the development stage, not access to these files. The accompanying block-log, optimizer-spectrum and scalar endpoint modules are additional supporting results. The finite induction module assumes site estimates which the full channel proof must still establish.

Use Lean 4.35.0-rc2 with Mathlib at commit `065356127b1dc0016f66b7283ce0ce2c4055aa55`. In a Mathlib checkout at that commit, run `lake exe cache get` or build dependencies locally. From that checkout, run `lake env bash /absolute/path/to/this/directory/replay.sh`. The script builds sources in dependency order into an isolated temporary directory, with trust zero and warnings treated as errors.

The full theorem, a standalone Challenge/Solution comparison, and a Palomar verification record are not included.

## Licensing

The Lean code in this directory is licensed under [Apache-2.0](LICENSE). The [full Lean release](https://github.com/jjtripodo-lgtm/symmetric-platypus-capacity/tree/5e178f30fb0230a940126a55aa6fecf6eb27f17a) is also licensed under [Apache-2.0](https://github.com/jjtripodo-lgtm/symmetric-platypus-capacity/blob/5e178f30fb0230a940126a55aa6fecf6eb27f17a/LICENSE).
