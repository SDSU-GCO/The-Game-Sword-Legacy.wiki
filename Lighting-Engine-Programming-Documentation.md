### Description
Our goal of this custom lighting engine is the creation of our own renderer component to replace the original Unity renderer component. The aim is to utilize modern rendering systems and Unity's new job system to increase performance and allow for a large number of light sources. This system will also remove pain points within Unity and give us full control over all aspects of rendering.

The job system is a multi-threading distribution system that allows for a crazy efficient 97% CPU usage on a 10-core processor. Utilizing this system, we aim to quickly distribute camera frustum culling to create a list of objects to send to the GPU. From this data, we will use "Deferred Texturing with Clustered Lighting" to optimize lighting and allow for easier customization of the system. The custom renderers will hold custom culling and material data and give the render pipeline direct access to the visible renderers. We will then utilize Unity's built-in renderers under-the-hood to send the data to the GPU.
***

### API
Nothing here yet! (Coming Soon™)
***

### Milestones
#### Phase 1 - Get our feet wet.
* `[0% Progress]` **Goal 1: Create a simple custom render pipeline and renderer.**

   * Build a simple _Scriptable Renderer Pipeline_(SRP) which clears the camera and loops through all of the custom renderers in the scene and draws some value (likely a constant color) associated with the custom renderer on the objects. Use command buffers for the rendering.
   * Build a custom mesh renderer that adds itself to the global list during `OnEnable()` and removes itself during `OnDisable()`. It requires Unity's mesh renderer component.

#### Phase 2 - Core algorithms.
* `[0% Progress]` **Goal 2: Write a naive C# frustum culling job and a debugging system.**

   * Utilizing the Unity C# job system, design and create a C# frustum culling job and a debugging system to accompany it.
   * Write filtering jobs that will separate renderers into several different queues based on a Queue Mask, static vs dynamic, and a Layer Mask (or pre-filter them into separate global lists which might be a win if this data is constant).

* `[0% Progress]` **Goal 3: Develop a Multi-pass system.**

   * Pass 1. Draw the G-buffer.  
   * Pass 2. Encode materials into the depth buffer.  
   * Pass 3. Draw the material properties. (Draw a basic unlit texture)  

* `[0% Progress]` **Goal 4: Produce a *light-list* and assign it to clusters.**

   * Create a custom light component that is added to a global list.
   * Create a global buffer for two types of lights: non-clamped light (Directional Light) and clamped light (Clamped Directional Light, Point Light, Spot Light, Area Light, Line Light, ect.)
   * Create a starting offset 3D buffer for the clusters.
   * Create the cluster linked list of light indices. Bonus points if the lights are consecutive in a cluster.

#### Phase 3 - Features we can add as we want them. Steal this from Unity as much as possible.
* `[0% Progress]` **Goal 5: Add proper shading and lighting calculations for opaque objects.**

   * Implement PBR Standard.
   * Implement PBR Anisotropic.
   * Implement PBR Clear Coat.
   * Implement PBR Transmission.
   * Implement PBR Subsurface Scattering (Split Lighting).
   * Implement PBR Irridescence.
   * Implement Cel Shaders.
   * Support Shader Graphs and/or surface shaders to feed the above shading models.

* `[0% Progress]` **Goal 6: Add shadow support.**

   * Generate static shadow atlas.
   * Render directional light (non-clamped) shadow cascades for dynamic objects.
   * Render clamped light shadows for dynamic objects. Associate this per visible light rather than all lights in scene.

* `[0% Progress]` **Goal 7: Add Light Cookies support.**

   * Generate 2D cookie atlas.
   * Generate 3D cookie atlas.

* `[0% Progress]` **Goal 8: Add transparent object support.**

   * Use a set of forward passes for transparency.
   * Note this does not include alpha testing.
   * Add distortion support.
   * Add shader models which take advantage of transparency properties.

* `[0% Progress]` **Goal 9: Add post-processing support.**

   * Render out required properties such as normals and reflection strength and motion vectors.
   * Fill in Post Processing Stack callback parameters.

* `[0% Progress]` **Goal 10: Add decal support.**

   * For non-blending decals, draw the decal to the GBuffer after the opaque pass. 
   * For blending decals, store in a clustered acceleration structure (cheese structure).

* `[0% Progress]` **Goal 11: Optimize Everything.**

   * Use a Bounding Volume Hierarchy or mega-voxel structure for culling.
   * Implement some form of occlusion culling.
   * Add instancing renderers.
   * Add offscreen low res particles support.
   * Add LOD renderers.
   * Add custom renderer types and hooks.

* `[0% Progress]` **Goal 12: Add Global Illumination and ambiance support.**

   * Use either Enlighten lightmapping or voxel cone tracing for GI.
   * Add volumetric effects such as atmospheric scattering.
   * Add procedural skybox with cloudscapes.


***

### Extra Goals
* Create a Custom Mesh Renderer  
* Create a Custom Skinned Mesh Renderer  
* Create a Custom Material System  
***

### Background
* Forward Rendering
* Deferred Rendering
* Tiled Rendering
* Clustered Rendering
* Deferred Texturing with Clustered Lighting
* Job System
***

### Terminology
 * **Waffle:** Group of threads in lock-step.  
 * **Salad Pass:**  The texturing and the shading pass.  
 * **Cheese Structure:** Clustered Light Acceleration Structure.
***