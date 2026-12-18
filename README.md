# Vulkan Rendering Engine

A 3D graphics rendering engine made with C++ 20 using the Vulkan API. It implements numerous advanced rendering
techniques, optimization techniques, and a GUI scene editor. For a further description of features, look below.


## Preview

### PBR + Image Based Lighting

![](img/IBL2_gizmo_bloom.png)


### Bloom Effect

![](img/bloom1.png)

![](img/bloom2.png)


### Screen Space Ambient Occlusion (SSAO)

![](img/ssao.png)

### Shadow Mapping

![](img/shadow_mapping.png)

### Wireframe Rendering

![](img/wireframe.png)


## Features

Implementation of a variety of rendering techniques:
- Physically based rendering using the metallic workflow
- Image based lighting 
- Bloom
- Screen space ambient occlusion (SSAO)
- Cascaded shadow mapping
- Omnidirectional shadow mapping
- Spot shadow mapping
- Wireframe rendering
- Skybox
- MSAA
- HDR

Optimizations techniques:
- Compute based light culling
- Instanced rendering
- Asynchronous asset loading
- Face culling
- Depth prepass + early depth test
- Precompiled headers

Scene editor:
- Functionality:
  - Hierarchical node graph
  - Window docking
  - Drag & drop
  - Import file dialogs
  - Node copy-pasting, duplicating, renaming, deleting
  - Asset inspection and customization
- Hierarchical scene graph that contains node creation, drag and drop, copy-pasting, renaming, and deleting
- Infinite grid
- Transform gizmos
- Coordinate system gizmo
- World space light icons
- Camera with view and first person modes


## How to Use


### Model Loading

- To load a model, right click inside the "Assets" panel and select **import**. That will open an import dialog with some
  import options. Select the model and click **Ok**.
- Right-click on a loaded model to delete or rename it. 
- Left-Click on a model to highlight it. Highlighted models will show up in the "Inspector panel".
- The model's details can be viewed in the inspector.
- The model's material properties can be manipulated in the inspector.
- Only the GLTF file format is supported (*.gltf, *.glb).


### Environment Map Loading 

- To load a new environment map, click "Import New" under the "Image Based Lighting" header in the Renderer panel.
- Only equirectangular HDR images are supported (*.hdr).


### Scene Graph

Use the following options to manipulate the node hierarchy of the scene graph:
- Drag and drop to move nodes. To make a node a root, drag it onto the empty space at the bottom of the panel.
- Click on a node to highlight it. Highlighted nodes will show up in the inspector panel, where their transform and
  other options can be manipulated.
- Press right click inside the Scene Graph panel to spawn a popup menu. The following functionality is included:
  - Cut, copy, paste, duplicate
  - Node renaming
  - Node deletion
- The following node types can be created through the popup:
  - Empty nodes
  - Light nodes: directional, point, and spot
  - Nodes generated from a loaded model


## Dependencies

- GLFW
- GLM
- GLSLC
- Assimp
- ImGUI
- STB
- nlohman::json
