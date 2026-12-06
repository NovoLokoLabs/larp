# NovoLokoLabs selected-PR CNF build

Base: upstream stable v1.1.11 (`0ef11a7`), merged into the preserved custom branch.

Integrated PRs: #600 (particle interpolation), #708 (DualSense), #590
(DLSS/Streamline history, including #554), #432 (wave32 tiled shadows),
#552 (pipeline compilation/cache), #763 (audio and driving stutter),
#709 (range allocator race), and #591 (Darner screen-effect controls).
PR #376 is the adapter/driver-scoped PSO-cache prerequisite for #552.
All changes retain their original authors in Git history.

Upstream now contains #640. Its built-in unlocker must remain disabled with
`LARP_MFG_UNLOCK=0`; the existing external MFG integration remains selected.
The newer alternative #779 was not stacked on the overlapping #552.

The update retains #552's sharded cache/heavy-compute scheduling and #763's
drop grace while adding v1.1.11 drawn-pipeline residency and hold-worker
priority. New upstream XMA locking/scheduling supersedes #763's older voice
layout; its Opus scratch-buffer reuse and denormal controls are retained.
The #708 byte-based DualSense decoder and the quiet-state fix are retained.

PR #1249's one-program LanePairs rule for CS_ShadowRenderTiledMiscCB is
included for the remaining local-light squares. The extracted local shader
validated and created a D3D12 pipeline on the user's RTX 3090 offline.
Actual visual correction still needs gameplay confirmation. No other shader
source differs from the preceding custom build, so keep its existing cache.

Deployment preference: depth_of_field=off; other new screen effects keep
their defaults. Do not disable dark_edges as a workaround for lighting:
its incomplete matcher can itself produce square artifacts.

Validation on Windows / RTX 3090:

- Combined CPU-capable suite before the final residency test: 389 passed;
  final shader/GPU rerun: 153 passed; upstream ignored tests retained;
  four existing SM6.6 GPU buffer tests excluded after failing to acquire
  an SM6.6 device in the standalone Windows test harness (SM6.5 exposed).
- Optimized release executable and replacement shaders built successfully.
- No gameplay, visual correction, DualSense hardware, DoF runtime, MFG
  runtime or full shader-cache reuse claim follows from these offline checks.
- Keep stable executable, saves and original cache intact. Use a separate
  custom cache; translator changes require fresh translation and warmup.

Darner and shared Menyoo artifacts are not modified by this host-only build.
