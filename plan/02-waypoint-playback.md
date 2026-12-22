# 2 · Generate and play a terrain flythrough

**Deliverable:** Opening a scene in Panda3D plays a generated five-second flight with forward and downward views. The user can pause, resume, restart, or edit the saved waypoints and replay.

- Use the terrain mesh in the rendered GLB. The demo and generated scenes identify that mesh by name. At authoring time, use the visible trail as the flight corridor when one exists. Otherwise use a traverse across the middle of the terrain.
- Sample the corridor at its start, middle, end, and bends. Query the mesh height along each segment, add a default three meters of ground clearance, and insert intermediate waypoints where interpolation would cut through a ridge. Keep the route inside the terrain bounds. Adjust the corridor if scenery blocks the camera.
- Face the rig along the route and assign timestamps proportional to distance traveled. Save world-space positions, headings, and timestamps in scenario.yaml. Playback and MP4 export use the same sampler and saved route.

**Acceptance:** Generate the route on the sloped fixture and play it twice. Check terrain clearance along the interpolated path, distinct forward and downward views, and identical camera poses at matching timestamps. Edit one waypoint and verify that both views follow the revised flight.
