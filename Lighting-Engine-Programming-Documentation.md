### Description
Our goal of this custom lighting engine is the creation of our own renderer component to replace the original Unity renderer component. The aim is to utilize modern rendering systems and Unity's new job system to increase performance and allow for a large number of light sources. This system will also remove pain points within Unity and give us full control over all aspects of rendering.

The job system is a multi-threading distribution system that allows for a crazy efficient 97% CPU usage on a 10-core processor. Utilizing this system, we aim to quickly distribute camera frustum culling to create a list of objects to send to the GPU. From this data, we will use "Deferred Texturing with Clustered Lighting" to optimize lighting and allow for easier customization of the system. The custom renderers will hold custom culling and material data and give the render pipeline direct access to the visible renderers. We will then utilize Unity's built-in renderers under-the-hood to send the data to the GPU.
***

### API
Nothing here yet! (Coming Soon™)
***

### Milestones
* `[0% Progress]` **Goal 1: Create a simple custom renderer.**

   * Build a simple _Scriptable Renderer Pipeline_(SRP) which loops through all of the custom renderers in the scene and draws some value associated with the custom renderer on the objects. Every custom renderer adds itself to the global list during `OnEnable()` and removes itself during `OnDisable()`.

* `[0% Progress]` **Goal 2: Write a naive C# frustum culling job and a debugging system.**

   * Utilizing the Unity C# job system, design and create a C# frustum culling job and a debugging system to accompany it.

* `[0% Progress]` **Goal 3: Develop a Multi-pass system.**

   * Pass 1. Draw the G-buffer.  
   * Pass 2. Encode materials into the depth buffer.  
   * Pass 3. Draw the material properties. (Draw a basic unlit texture)  

* `[0% Progress]` **Goal 4: Produce a *light-list* and assign it to clusters.**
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