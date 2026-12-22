# 1 · Project and camera viewer

**Deliverable:** A Python 3.12 uv application that previews a known scene through two independently configured cameras.

- Initialize the packaged application in the existing directory. Keep the tutorial, declare dependencies and the `terrain` entry point in `pyproject.toml`, and record `uv.lock`.
- Bundle a small original GLB with a sloped surface and asymmetric landmarks. Provide a five-second example YAML with scene path, resolution, FPS, timestamped positions and headings, and two camera mounts. Define each lens by horizontal field of view and near/far clipping distances. Document angles in degrees and positions relative to the rig in meters.
- Implement `uv run terrain preview scenario.yaml`. Interpolate positions linearly and headings over the shortest arc. Sample the rig once per timestamp. Parent forward and downward cameras to it, with default pitches of 0° and −90°.
- Render each camera into a named fixed-resolution texture. Display both textures side by side in a single Panda3D window with preserved aspect ratios.

**Acceptance:** From a clean environment, run `uv sync --locked` and open the example. Verify forward/down orientation using the landmarks. Change only the downward lens in YAML and verify that only its framing changes. Resize the window and confirm that capture dimensions stay fixed.
