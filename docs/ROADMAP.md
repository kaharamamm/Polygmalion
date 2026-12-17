# Roadmap

The owner selected the scope. The sequence below is proposed. Before each stage, agree on fixtures, costs, risks and evidence. Stop at the review point and record the decision. No sprint is in progress.

| Stage | Deliverable | Evidence to proceed |
| --- | --- | --- |
| 0 · Host readiness | Confirm that Hermesona can assign a task, relay tools, display results and preserve a decision. Identify provider gaps. | A local mock job survives a chat ending and returns one reviewable revision. No paid calls. |
| 1 · Smallest working studio | Import a local image and a rigged GLB with one clip. Save a project, show both assets in the desktop app and expose the same preview through MCP. | Close the host and reopen the project standalone. Close the studio window and review from the host. Both show the same revision and verdict. |
| 2 · General image workflow | Create variations, edit, compare, approve and export images. Keep provider settings, source references and rights. | Switch between two adapters, including a local fixture, without losing an approved master. Export a transparent icon and a landscape illustration. |
| 3 · Production references | Fit a mannequin, lock scale and pose, generate four consistent views and inspect landmarks. Extend the same camera rules to props. | Catch intentional thumb, elbow, scale and silhouette faults. Export one aligned set for the Tripo website. |
| 4 · Model intake | Inspect a returned model, units, topology, materials, UVs and textures. Produce optimized copies and compare under game lighting. | Original hash unchanged. Compare triangle and texture budgets. Verify scale and material round trips. |
| 5 · Rigging | Fit a humanoid, edit joints and weights, bind face and fingers and run the stress suite. | Pass [quality checks](QUALITY.md) on three different bodies without per-character code changes. Flag failed fits. |
| 6 · Motion | Timeline, poses, retargeting, contact correction, procedural controls, clip library and prop constraints. | Transfer a walk and reach across body proportions. Verify planted feet and grip from more than one view. |
| 7 · Performance capture | Video or webcam motion, smoothing, contact cleanup, voice-driven jaw, timed mouth shapes, eyes and expressions. | Compare captured and cleaned clips. Test silence and lip closure. Confirm model, training-data and performer permissions before use. |
| 8 · Secondary motion | Skirt, clothing, hair, attachments, tails and wings. Bake simulations where appropriate. | Demonstrate crouch and run without visible collapse. Measure bake size and playback cost. |
| 9 · Production delivery | Reusable library, batch jobs, asset history, export profiles, optimization and integration tests. | Reimport FBX in Unity and GLB in a web viewer. Check animation, rig, textures, morphs, scale and measured performance. Test recovery after interruption. |
| Later experiment | Compare alternative 3D generators against Tripo, including commercially usable local models. | Use identical approved references. Compare anatomy, resemblance, topology, UVs, cleanup minutes, rig success, time, cost, VRAM and licensing. Drop the experiment if it offers no practical gain. |

## First implementation brief

After explicit kickoff, take one rights-cleared fixture image and one animated model. Implement only import, persistent revision IDs, a rotatable preview, playback, review and reopen. Use a fake slow job to test interruption. Give the worker and host separate tests. Have a second contributor reproduce the round trip from a clean checkout. Report screenshots, failed cases, versions and next decision. Do not train a model or build the full editor in this step.
