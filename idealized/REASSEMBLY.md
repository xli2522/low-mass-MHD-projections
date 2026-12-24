# Reconstruct split archives

Seven archives exceed GitHub's 100 MiB file limit. Each is stored as two byte
chunks named `<original>.tar.gz.part1` and `<original>.tar.gz.part2`.
Both chunks are required to reconstruct the original archive.

From the repository root, run:

```bash
cd idealized
for first in */*.tar.gz.part1; do
    archive="${first%.part1}"
    cat "$first" "${archive}.part2" > "$archive"
done
sha256sum -c split-archives.sha256
```

All seven checksum checks should report `OK`. The reconstructed filenames
match the paths in `catalogue.csv`. The remaining archives are stored intact.
Git LFS is not required.
