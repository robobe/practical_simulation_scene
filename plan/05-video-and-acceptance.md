# 5 · Video and release acceptance

**Deliverable:** A playable photorealistic landscape, a documented offline playback command, and a video of its waypoint flight.

- Implement the wizard export action and `uv run terrain render scenario.yaml --output flight.mp4` with the same rig sampler and textures as preview. Sample at frame index divided by FPS, up to but excluding the end time.
- Keep frames independent through capture. Each has camera ID, frame index, simulation timestamp, dimensions, row stride, and top-down RGB8 pixels. Compose forward on the left and down on the right only for the MP4 encoder. Use FFmpeg H.264 and publish the file after encoding succeeds.
- Document uv setup, external executable and MCP prerequisites, GUI use, waypoint editing and playback controls, and offline replay in the project README.

**Release checks**

1. Generate the dry valley using the wizard. Compare the skyline, winding trail, and vegetation with the input photo. Review forward and down frames at the start, midpoint, and end for floating geometry, holes, stretched textures, and camera clipping.
2. Play, pause, and restart the generated route on the exported scene. Confirm that the camera stays above the terrain throughout the flight. Check both cameras have matching indices and timestamps throughout capture.
3. Use ffprobe to verify 150 frames at 30 FPS for the five-second example and 2560×720 output for two 1280×720 cameras. Inspect decoded frames for correct orientation and absence of GUI overlays.
4. Reopen and render the completed revision with Blender and Codex closed and network access disabled. Force an encoder failure and verify that no partial recording replaces a completed one.
