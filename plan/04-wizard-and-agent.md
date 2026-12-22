# 4 · Desktop wizard and agent loop

**Deliverable:** A PySide6 window launched by `uv run terrain wizard` with an image picker, optional prompt, Generate button, job progress, and actions for preview and video export.

- Accept JPEG, PNG, and WebP. Explain at generation time that the photo and prompt go to the signed-in Codex provider. Use the reference as the brief when the prompt is empty. Explicit directions can change the landscape, lighting, or camera route.
- Start Codex CLI as a background process with the image and prompt. Consume its JSON event stream for progress. Give it the Blender MCP and a job-scoped harness MCP with tools for Poly Haven search, asset download, and Panda3D draft stills. Fetch compatible models, texture sets, and HDRIs with their dependencies. Identify the application in API requests, show source credit, and cache completed downloads. [Poly Haven API](https://polyhaven.com/our-api)
- Run one authoring pass. Export the draft and capture forward/down frames along the route. Give Codex the reference and these frames for one refinement pass covering composition, surface detail, shadows, and camera clearance. Validate the revised bundle before marking it ready.
- Keep the GUI responsive. Save each run in its own revision directory. On failure, surface the failing stage and keep the previous successful revision available. Launch preview and encoding outside the GUI event loop.

**Acceptance:** Generate from the tutorial image alone, then generate a new revision requesting late-afternoon light and a lower flight. Compare the actual Panda3D views and route. Interrupt an asset download or disconnect Blender and verify the GUI reports the failure without replacing the working revision.
