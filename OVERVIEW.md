# Semantic Spatial — Robotics World Model UI

## Original Prompt
> Make a ui only demo app of building robotics world models where you're looking at the camera view is going to computer vision and again identifying objects with sigma 3D. You have a semantic layer where you can talk to it and you can understand what it's looking at. When it comes to interacting, it turns the object that you ask it to interact with, like a chair, into a 3D object using sigma 3D, which turns an image into a 3D object. You can learn how to interact with it by telling it what to do with it. It looks at video to do these things with a video training set. It tries to perform the actions, and there is a camera for training that's looking at it. It balances with the camera that is looking at it with its own sensors, with the video that it had, and tries to perform that action and manipulate the world.

---

## Checkpoint 1 — Initial UI Build
Built a single-file `index.html` demo with 5 major sections:

1. **Camera Feed (CV)** — Animated canvas simulating live RGB-D camera with bounding boxes, confidence scores, depth labels, corner brackets, scan line, 8 detected objects (chair×2, table, bottle×3, box, laptop). Objects drift slightly to simulate live feed. Tracking ray shows robot targeting the nearest bottle.

2. **Sigma 3D Panel** — CSS 3D wireframe cube with rotating mesh. Object selector buttons (chair, table, bottle, box) rebuild the mesh and update vertex counts. Includes a depth map thumbnail. Each selection posts to the semantic chat.

3. **Video Training Dataset** — Grid of 6 animated video thumbnails with action labels (pick-up-bottle, place-on-table, push-chair, etc.), duration, and stick-figure previews. Training progress bars animate upward over time.

4. **Semantic World Model (Chat)** — Natural language interface. Type commands like "pick up the bottle" and the system responds with reasoning: object localization → Sigma 3D mesh → video dataset query → trajectory planning → execution. Keyword routing for pick/place/push/grasp.

5. **Sensor Fusion + Reinforcement** — 4 live mini-charts: gyroscope, acceleration, joint torque, camera confidence. Action execution pipeline with status dots (done/active/pending). RL reward bar updates in real-time showing camera+sensor+video balance score.

**Files:** `index.html` (self-contained, no dependencies)
