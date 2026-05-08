# Acceleration Data Structures

A real-time spatial partitioning and intersection framework built in **C++**, focused on accelerating **visibility queries**, **ray intersection**, and **physics collision detection** using multiple hierarchical and grid-based acceleration structures.

This project explores optimization techniques commonly used in modern rendering engines and physics systems to efficiently handle both **static** and **dynamic** scenes.

The framework also includes extensive debugging and visualization tools for inspecting structure layouts, analyzing traversal behavior, measuring construction costs, and evaluating real-time performance impact.

### Debug & Performance Analysis
A complete in-engine debugging interface allows real-time inspection and analysis of all acceleration structures.

- Visualize hierarchy subdivision and node distribution
- Debug traversal and collision queries in real time
- Compare performance between different structures
- Display construction times, query times, and computation counts
- Inspect frustum culling efficiency and intersection statistics

### Uniform Grid
Static geometry is accelerated using a uniform spatial grid for efficient frustum culling and ray intersection tests.

- Space subdivided into fixed-size cells
- Fast broad-phase visibility queries
- Efficient ray traversal through uniform regions
- Well suited for evenly distributed geometry

<p align="center">
  <img src="IMAGES/UniformGrid.webp" width="70%" />
</p>

### Bounding Volume Hierarchies (BVH)
Static scenes are accelerated using Bounding Volume Hierarchies for frustum culling and ray intersection tests.

- Hierarchical bounding volume organization
- Supports both top-down and incremental construction
- Efficient traversal minimizing intersection tests
- Optimized for large static environments

<p align="center">
  <img src="IMAGES/BVH_Full.webp" width="70%" />
</p>

<p align="center">
  <img src="IMAGES/BVH_0.webp" width="45%" />
  <img src="IMAGES/BVH_1.webp" width="45%" />
  <img src="IMAGES/BVH_2.webp" width="45%" />
  <img src="IMAGES/BVH_3.webp" width="45%" />
</p>

### Octree Spatial Partitioning
Dynamic scene collision testing is accelerated using an octree-based spatial subdivision system.

- Recursive subdivision into eight spatial regions
- Efficient handling of dynamic object updates
- Location-code hashing for fast node access
- Optimized broad-phase collision detection

<p align="center">
  <img src="IMAGES/Octree_off.webp" width="45%" />
  <img src="IMAGES/Octree_on.webp" width="45%" />
  <img src="IMAGES/Octree_off_collisions.webp" width="45%" />
  <img src="IMAGES/Octree_on_collisions.webp" width="45%" />
</p>

### GJK Collision Detection
The framework implements the Gilbert–Johnson–Keerthi (GJK) algorithm for efficient convex collision detection.

- Fast intersection testing between convex shapes
- Support for dynamic collision queries
- Real-time simplex visualization and debugging
- Step-by-step algorithm inspection tools

<p align="center">
  <img src="IMAGES/GJK_minkowski.webp" width="70%" />
</p>

<p align="center">
  <img src="IMAGES/GJK_1.webp" width="45%" />
  <img src="IMAGES/GJK_2.webp" width="45%" />
  <img src="IMAGES/GJK_3.webp" width="45%" />
  <img src="IMAGES/GJK_4.webp" width="45%" />
</p>