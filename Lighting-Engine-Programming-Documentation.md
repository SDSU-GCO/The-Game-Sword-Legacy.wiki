### Description
Our goal of this custom lighting engine is the creation of our own renderer component to replace the original Unity renderer component. The aim is to utilize modern rendering systems and Unity's new job system to increase performance and allow for a large number of light sources. This system will also remove pain points within Unity and give us full control over all aspects of rendering.

The job system is a multi-threading distribution system that allows for a crazy efficient 97% CPU usage on a 10-core processor. Utilizing this system, we aim to quickly distribute camera frustum culling to create a list of objects to send to the GPU. From this data, we will use "Deferred Texturing with Clustered Lighting" to optimize lighting and allow for easier customization of the system. The custom renderers will hold custom culling and material data and give the render pipeline direct access to the visible renderers. We will then utilize Unity's built-in renderers under-the-hood to send the data to the GPU.
***

### API
Nothing here yet! (Coming Soon™)
***

### Milestones
#### Phase 1 - Get our feet wet.
* `[60% Progress]` **Goal 1: Create a simple custom render pipeline and renderer.**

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
   * Render directional light (non-clamped) shadow cascades for dynamic objects (or everything if the light moved).
   * Render clamped light shadows for dynamic objects (or everything if the light moved). Associate this per visible light rather than all lights in scene.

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

### Goal 1 Details
The first place you need to go to is here: [Basic Render Pipeline](https://github.com/Unity-Technologies/ScriptableRenderPipeline/blob/master/TestbedPipelines/BasicRenderPipeline/BasicRenderPipeline.cs)

Notice that there are three classes in this particular C# file. The first is `BasicRenderPipeline` inheriting from `RenderPipelineAsset`. RenderPipelineAsset inherits from `ScriptableObject`, which means it is an asset type and we can create instances of it in the project folder. This class has two jobs: store predefined settings and generate class instances that drive the rendering and lighting.

So what kind of settings can this RenderPipelineAsset hold? It can hold the number of clusters the screen is divided into, or it could hold the number of waffles in a tile. It may hold the max number of lights that can be viewed at once, the max number of indices to lights that can be stored in the Cheese structure, the number of lights that are allowed to cast realtime shadows, the max number of cookies, the max number of decals in the Cheese structure, MSAA sampling mode, default shaders and materials, you get the point. If not, here is an example that has some of these things: [Lightweight Pipeline Asset](https://github.com/Unity-Technologies/ScriptableRenderPipeline/blob/master/ScriptableRenderPipeline/LightweightPipeline/LWRP/Data/LightweightPipelineAsset.cs)

The second thing you'll see in the BasicRenderPipeline is some code that allows for the creation of the asset using a menu item. This has a hardcoded path. You can see how LightweightPipeline does it where it adds an icon and allows the user to edit the name, and then once the name editing is done, the actual asset is created. In that case, all the code regarding LightweightPipelineResource does not apply. 

So your first challenge is to create our lighting engine branding. HDRenderPipeline is already taken, so come up with a name for our render pipeline as {CustomName}RenderPipeline. 

Second, you need an icon that brands our render pipeline. Find a square image (like a 512x512) and import it into your Unity Project wherever it makes sense.

Third, create a new script named {CustomName}RenderPipelineAsset. Edit this script to include a namespace (you can make it an extended namespace if you like) and make the class inherit from RenderPipelineAsset. Include the following code at the top:
```csharp
using UnityEngine;
using UnityEngine.Experimental.Rendering;
#if UNITY_EDITOR
using UnityEditor;
using UnityEditor.ProjectWindowCallback;
#endif
```

First add a public color field to the class.

Now add some code that will add a menu and create an asset. The menu should be at "{CustomName} Rendering/Create/Render Pipeline Asset". You'll need to wrap it in a `#if UNITY_EDITOR #endif` block. After you get that working, your next step is to create the asset the fancy way. First, fetch your icon using the following:
`var icon = EditorGUIUtility.FindTexture({string of your icon name});` Then use:
`ProjectWindowUtil.StartNameEditingIfProjectWindowExists(0, ScriptableObject.CreateInstance<{Some inner class name that inherits from EndNameEditAction}>(), "{Default Asset Name}.asset", icon, null);`

I'll let you figure out from the example how to write the EndNameEditAction inheriting class. The steps in the Action override that you need are: Create Instance, Initialize the color of the instance, create asset, and call `ProjectWindowUtil.ShowCreatedAsset({instance});`

Now that that's done, you should be able to create and delete these assets in the project window in Unity. However, you'll notice the icon doesn't stick. To make the icon stick, select the script, and click on the C# icon. The "other" option will let you select the icon. It will change the icon of the C# script, as well as all the assets the script produces.

Everything that we have done so far works for any ScriptableObject, not just RenderPipelineAsset types. So let's get into building a custom render pipeline!

Create a script called {CustomName}RenderPipeline. Add the same namespace as the previous script and use the UnityEngine.Experimental.Rendering namespace as well as the UnityEngine.Rendering namespace. This class will inherit from `RenderPipeline`. 

Unlike the asset, a RenderPipeline is a runtime-only class. Our asset can actually create several of them and swap between them if we want it to, but we won't because these RenderPipeline classes can reserve quite a bit of memory, especially VRAM. 

Now the coolest thing about RenderPipeline classes is that we actually get to define their constructor and destructor! So let's take advantage of that constructor. We'll use it to get a reference back to the asset and read its values. Add a private reference field, and then request the asset in the constructor. Then inside the constructor, assign the field. 

Let's head back to {CustomName}RenderPipelineAsset.cs. This is our factory of our custom RenderPipelines, so we want to be able to create our custom RenderPipeline from here. Look back at `BasicRenderPipeline.cs` and see if you can't figure this one out!

Got it?

Good.

Now let's get into some rendering! To start, we need to attach our asset to Unity so it knows to create our pieplines. Edit->ProjectSettings->Graphics is where we need to go.

Our next step is to override the `Render` method. Here's the documentation for this: [RenderPipeline.Render](https://docs.unity3d.com/2017.3/Documentation/ScriptReference/Experimental.Rendering.RenderPipeline.Render.html)

The first thing we need to do is call the base class Render method. This just does some validation for us. After that, we get to do what we want. You may have noticed that BasicRenderPipeline delegates all the rendering to a static class. If we were drunk, we could delegate our rendering to a MonoBehaviour attached to a rock at the bottom of the lake in World 1. But we're going to try to keep our code close to home and not deal with a pasta mess.

Your next challenge is to clear all of the cameras render to the color chosen in the asset. To do this, you need to employ the power of a `CommandBuffer`. Documentation here: [CommandBuffer](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/Rendering.CommandBuffer.html)

However, this is a class, which means it is a reference type. That means that when we destroy them or let them go out of scope, we accumulate garbage that our garbage collector has to deal with. Since CommandBuffer instances can be reset, we could cache them, but then we have to pass these references all over the place and keep track of them in three different places (fields, constructors, and methods using them). YUCK! 

The better solution is something called pooling, and fortunately Unity already figured this one out for us. Copy [this script](https://github.com/Unity-Technologies/ScriptableRenderPipeline/blob/master/ScriptableRenderPipeline/Core/CoreRP/CommandBufferPool.cs) into your project. It is a static class, so call `CommandBufferPool.Get("Optional argument to name your shiny new CommandBuffer")` when you need a CommandBuffer and call `CommandBufferPool.Release({your CommandBuffer variable}) when you are done with it.

To get a better understanding of what we will be doing next, you need to understand Command Queues. Command Queues are a set of instructions stored in a queue that will get executed later on. `ScriptableRenderContext` and CommandBuffer are both command queues. Calling most methods to them simply adds a command to their queue. And CommandBuffers can even be cleared with `Clear()`. What is important to note is that adding an `ExecuteCommandBuffer` command copies the contents of the CommandBuffer to the ScriptableRenderContext, so it is safe to dump the contents of a CommandBuffer immediately afterwards. CommandBuffers are automatically cleared when released to the pool and are always empty when fetched from the pool.

The other thing to know about is render targets (essentially GPU pixel outputs, be it texture or monitor display). The is only one active render target (or array of render targets) a GPU can process at a time, so we often have to switch targets before executing anything. 

So to clear the cameras to a background color, you need to do the following for each camera: `SetupCameraProperties` (the method handles setting the active render target to the camera's), clear the active render target to the desired color using a CommandBuffer, and attach the CommandBuffer to the ScriptableRenderContext. Don't forget to submit your context when you are done!

Did you get it working? Can you change the background color by changing the color value? Sweet!

Alright. Ready to get that custom renderer Monobehavior? Make that script, tell it to execute during edit mode, and require it to have a MeshRenderer. Store the MeshRenderer as a property with a public get private set during OnEnable. Then in the {CustomName}RenderPipelineAsset, create a public static list of your custom renderers. Each custom renderer component should add itself to that static list during OnEnable and remove itself during OnDisable. 

During rendering, you'll be able to fetch these along with the cached MeshRenderers where you can find the material. You'll need to use pass at index 0 and your materials should use an unlit color shader, and all rendering should be done using CommandBuffers. For this unlit color shader, you can use the one below, but make sure to change the name of the RenderPipeline as noted in the comments.

```shaderlab
//Update your path name for selecting the shader here
Shader "YouForgotToGiveThisShaderAPathName/Unlit Opaque Color"
{
    Properties
    {
        _Color("Tint", Color) = (0.5, 0.5, 0.5)
    }

    

    SubShader
    {
        //Update to use your render pipeline. It should be named after the runtime class (LightweightPipeline), not the asset (LightweightPipelineAsset)!
		Tags { "RenderType" = "Opaque" "RenderPipeline" = "YouForgotToUpdateTheNameOfYouRenderPipelineHere"}
		
		Pass
        {
            //Lightmode is the shader pass name
			Tags { "LightMode" = "Base" }
            HLSLPROGRAM
            #pragma multi_compile_fog
            #pragma vertex Vertex
            #pragma fragment Fragment

			#include "UnityCG.cginc"

			half3 _Color;

			struct Attributes
			{
				float4 position : POSITION;
			};

			struct Varyings
			{
				float4 position : SV_POSITION;
			};

			Varyings Vertex(Attributes input)
			{
				Varyings output;
				output.position = UnityObjectToClipPos(input.position);
				return output;
			}

			half4 Fragment(Varyings input) : SV_Target
			{
				return _Color;
			}

            ENDHLSL
        }
    }
}
```

If you manage to finish all that, your next step is to clean up the code and project file structure. Then commit this to GitHub as a new branch named {CustomName}_2017_3.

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