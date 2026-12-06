# NovoLokoLabs selected-PR CNF build

Base: upstream stable v1.1.6 (`c048b3a`).

Integrated PRs: #600 (particle interpolation), #708 (DualSense), #590
(DLSS/Streamline history, including #554), #432 (wave32 tiled shadows),
#552 (pipeline compilation/cache), #763 (audio and driving stutter),
#709 (range allocator race), and #591 (Darner screen-effect controls).
PR #376 is the adapter/driver-scoped PSO-cache prerequisite for #552.
All changes retain their original authors in Git history.

Excluded: #640 built-in MFG. The existing external MFG integration remains.
The newer alternative #779 was not stacked on the overlapping #552.

The only manual merge resolution keeps both test additions at the end of
`pipeline/make.rs`: #552's queue/interleaving tests and #763's drop-grace
test. No production conflict resolution was necessary after #376.

Deployment preference: depth_of_field=off; other new screen effects keep
their defaults. Do not disable dark_edges as a workaround for lighting:
its incomplete matcher can itself produce square artifacts.

Validation on Windows / RTX 3090:

- Combined CPU-capable suite: 243 passed; 13 upstream ignored tests;
  four existing SM6.6 GPU buffer tests excluded after failing to acquire
  an SM6.6 device in the standalone Windows test harness (SM6.5 exposed).
- Optimized release executable and replacement shaders built successfully.
- No gameplay, visual artifact, DualSense hardware, DoF runtime, MFG runtime,
  or shader-cache warmup/reuse claim follows from these offline checks.
- Keep stable executable, saves and original cache intact. Use a separate
  custom cache; translator changes require fresh translation and warmup.

Darner and shared Menyoo artifacts are not modified by this host-only build.
