# First version · Photorealistic terrain for Panda3D

A user selects a landscape photo, enters an optional prompt, and generates a scene in a native desktop app. Codex directs Blender through MCP and chooses assets from Poly Haven. Panda3D renders the forward and downward cameras of a waypoint-driven rig. The primary deliverable is a textured, playable 3D landscape with automatically generated waypoints. The tutorial’s dry valley is the first visual target.

## Milestones

Complete the milestones in order. Each ends with a runnable demonstration.

1. [Project and camera viewer](01-project-and-viewer.md) — prove both camera feeds on a small known scene.
2. [Waypoint generation and playback](02-waypoint-playback.md) — generate a terrain-following flight and play it in Panda3D.
3. [Blender authoring and export](03-blender-and-export.md) — produce a reusable scene bundle through MCP.
4. [Desktop wizard and agent loop](04-wizard-and-agent.md) — generate and refine the scene from a photo and prompt.
5. [Video and release acceptance](05-video-and-acceptance.md) — record synchronized video and validate the complete workflow.

## Runtime contract

A completed revision contains the input photo and prompt, editable `scene.blend`, visual `scene.glb`, `scenario.yaml`, and any additional runtime resources referenced by relative path. YAML records lighting, camera calibration and mounts, route, frame rate, asset provenance, and object IDs. Scene coordinates use meters, +X right, +Y forward, +Z up. The glTF loader handles the file format’s axis conversion. Saved revisions support offline preview and export.

The agent owns authoring decisions. The harness owns files, job state, validation, and capture. Panda3D samples the saved route on the playback clock. Each revision can be explored by replaying the route or editing its waypoints.

## Deferred

Map sourcing, manual object selection, additional LLM providers, PyBullet integration, collision meshes, drone flight dynamics, and live shared-memory or GStreamer transports. A single photo guides layout and appearance. Hidden surfaces and absolute scale are inferred.
