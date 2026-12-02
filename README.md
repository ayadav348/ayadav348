VR is real and the industry will take off in like 3 years trust

Cars r cool (3rd Gen NC Miata 🩷)

Everyone should be driving self driving cars or miatas no inbetween

neovim arch user cause i like pacman -Syu and for aura farming purposes

---
nerd stuff:  
### Focus: Spatial Computing, Robotics Vision, & Real-Time Systems

---

## Repositories and Projects

### Robotics and Computer Vision

* **Soft-Shell Robotic Manipulation and Vision** (In Progress)
* Combines a negative-pressure soft shell gripper, robotic arm (`arm3`), and computer vision (`FoundationPose` and real-time tracking).
* Moves from static pick-and-place to grasping moving targets on a conveyor belt for delicate or irregular objects.


* **[Sim-to-Real BEV Tracking Pipeline](https://github.com/ayadav348/spatial-bev-pipeline)** (C++, Eigen3, OpenCV, PyTorch)
* Cut tracking latency from 425.5ms to 3.22ms (132x speedup, 310+ FPS) using boot-time look-up tables with `cv::remap`.
* Built a heap-free 4D Kalman filter with fixed-size `Eigen3` matrices to track objects across 500ms sensor occlusions within 1.25m error per frame, plus a horizon-line photogrammetry calibration step for uncalibrated cameras.


* **[Spatial Telemetry Engine](https://github.com/ayadav348/spatial-telemetry-engine)** (Python, FastAPI, PostgreSQL, pgvector, Ollama)
* Local RAG pipeline over 3D autonomous-vehicle scene logs with schema-aware natural-language-to-SQL queries and `pgvector` HNSW indexing for sub-5ms lookups.
* Normalizes nuScenes and Waymo telemetry into one coordinate format with automatic ego-relative translation and quaternion-to-yaw conversion.



### Graphics and Extended Reality

* **[Shader-Based Speed Perception Driving Simulator](https://github.com/ayadav348/drivingsim)** (Godot, GDScript, GLSL)
* Uses a custom GLSL vertex/fragment distortion shader to create peripheral speed cues at constant linear speed, cutting CPU/GPU load by 50%.


* **[VR Whiteboard](https://github.com/ayadav348/VR-Whiteboard)** (Unity, C#, OpenXR, Azure DevOps)
* Real-time pixel interpolation for smooth VR drawing across OpenXR headsets, supported by Azure DevOps build and regression testing.



### Tooling and Web

* **[git-vector](https://github.com/ayadav348/git-vector)** (Node.js, Bash) | **[npm](https://www.npmjs.com/package/git-vector)**
* Async multi-repo Git telemetry CLI with 800+ global installs and shell-injection hardening.


* **[RU Origami Club Website](https://github.com/ayadav348/origamiclub)** (HTML, Tailwind CSS, JavaScript)
* Built and deployed `ruorigamiclub.org` with Vercel DNS routing.



---
