# Aeon Studio's slim Netgen

This repository is [NGSolve/netgen](https://github.com/NGSolve/netgen) at tag
`v6.2.2608`, unmodified (first commit), plus three files:

- `pyproject.toml`: builds the `aeon-netgen` wheel without Open CASCADE, the
  GUI and MPI (about 10 MB installed instead of about 100 MB).
- `.github/workflows/aeon-release.yml`: builds wheels for Windows, macOS
  (universal2) and Linux, CPython 3.12 and 3.13, and attaches them to the
  release `v<version>`.
- `AEON.md`: this note.

Netgen is LGPL-2.1-only (see `LICENSE`); this repository is its
corresponding source. Aeon Studio meshes a part's surface with its own
geometry kernel and passes the triangles to Netgen (`netgen.stl`,
`netgen.meshing`) to fill the volume with tetrahedra for its Simulation area.

To take a newer upstream: import the new tag's tree as one commit, re-apply
these three files, bump `version` and `NETGEN_VERSION_GIT`, and push to
`aeon-release`.
