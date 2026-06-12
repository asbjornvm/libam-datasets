# LIbAM-datasets

Graph datasets served to the [LIbAM](https://github.com/asbjornvm/libam) library.

LIbAM fetches files on demand (via [pooch](https://www.fatiando.org/pooch/)) and
caches them locally, so they are kept here rather than in the library repository. 
File  integrity is verified against sha256 hashes found in
`src/libam/datasets/_registry.py`.

## Layout

- Single-graph datasets are plain edge lists at the repository root, e.g.
  `bio-celegans.txt`, `inf-power.txt`.
- Attributed graph-pair datasets live in their own folder, e.g. `cora/` with
  `cora_s_edge.txt`, `cora_t_edge.txt`, `cora_s_feat.txt`, `cora_t_feat.txt`, and
  `cora_ground_True.txt`.

## Adding a dataset

Add the file or files here, register them in the LIbAM library by following its readme.