# Elmer example: redundant mortar rows on Dirichlet edges

Example for an ElmerFEM issue. Permanent-magnet machine, 60 degree sector, open circuit, 36 time steps, 200k unknowns.

- `case/`: Elmer mesh and input files. Run `ElmerSolver` inside `case/` (needs MUMPS, about 10 minutes). Phase voltages are `va`, `vb`, `vc` in `results/scalars.dat`; the columns are listed in `scalars.dat.names`.
- `cut-face-rim-devel.patch`: patch for ElmerFEM `devel` 68acf1531 (`git apply cut-face-rim-devel.patch`).

To use the patch, add this line to the boundary condition `sector_cut_right` in `case/boundaries.definitions`:

    Skip Already Constrained Dofs = Logical True
