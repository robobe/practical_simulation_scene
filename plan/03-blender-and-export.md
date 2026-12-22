# 3 · Blender authoring and export

**Deliverable:** A scene bundle authored through the official Blender Lab MCP integration and playable in Panda3D.

- Set up Blender 5.2 LTS alongside the existing Blender 4.0 installation. Configure the official add-on and its matching MCP server. Start a dedicated Blender session for the job and verify its identity before authoring. [Blender Lab setup](https://www.blender.org/lab/mcp-server/)
- Build continuous terrain with a named ground mesh. Match the reference skyline and trail layout, blend rock and soil at plausible texture scales, and place vegetation against the ground. Extend the detailed terrain across the camera route so the downward view holds up throughout the flight.
- Export textured geometry as GLB with embedded textures and compatible PBR materials. Bake procedural material effects as needed. Save the editable blend file and record environment lighting in YAML. Pack or copy dependencies so reopening the revision does not require the original asset cache.
- Load the exported scene in Panda3D, generate and save its waypoints using milestone 2, and check material appearance, shadows, and framing from both cameras.

**Acceptance:** Generate a bundle in a fresh job directory through MCP. Move it to another directory, close Blender, and replay the generated flight in Panda3D. Verify that no unrelated Blender session was changed.
