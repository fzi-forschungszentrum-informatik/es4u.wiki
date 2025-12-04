

# Blueprint API Reference

This page documents the C++ functions and events exposed to Blueprint classes in the Procedural Generators plugin. These methods allow child Blueprint classes to control the generation process, spawn assets, and query the underlying geometric data of the base C++ generator.

## 🏗️ AScriptableGeneratorBase (Base Class)

The core class that all specific generators (Spline, Building, Junction, etc.) inherit from. It provides the fundamental set of utility functions for asset placement and geometric queries along the generator's path.

### 1. Generation & Spawning Functions (`UFUNCTION(BlueprintCallable)`)

| Function Name | Return Type | Description | 
 | ----- | ----- | ----- | 
| **SpawnMesh** | `UStaticMeshComponent*` | Spawns a static mesh at a given `Transform`. Use this for individual, non-instanced objects. | 
| **SpawnDecal** | `UDecalComponent*` | Spawns a decal (projected texture) at a given `Transform`. | 
| **SpawnChildActor** | `UChildActorComponent*` | Spawns an Actor of a specified class, attaching it as a child. Ideal for adding complex, interactive elements. | 
| **SpawnSplineMesh** | `USplineMeshComponent*` | Creates a mesh component along a curve defined by a start/end point and their tangents. Useful for railings or cables. | 
| **SpawnGeneratorAsChild** | `AScriptableGeneratorBase*` | Spawns another generator and sets its parent info. Crucial for creating a hierarchical structure (e.g., a generator for road markings on a road spline generator). | 
| **ReplaceMaterialByName** | `void` | Finds a material slot by `MaterialName` on a component and replaces the material instance. | 
| **AttachChildActorToGenerator** | `void` | Explicitly attaches a child actor component to the generator, often used for snapping/alignment purposes. | 

### 2. Geometry & Path Query Functions (`UFUNCTION(BlueprintCallable)`)

These functions allow you to read the generated path data (usually from the `ParentInfo` or internal spline) at any point.

| Function Name | Return Type | Description | 
 | ----- | ----- | ----- | 
| **GetTransformAtDistance** | `FTransform` | **Core:** Gets the world or local space `Transform` (location, rotation, scale) at a distance `t` along the generator's path. | 
| **GetTangentAtDistance** | `FVector` | **Core:** Gets the tangent (forward direction) vector at a distance `t` along the path. | 
| **GetMaxDistance** | `float` | Returns the total length/distance of the path for a given `MetaID` (for generators with multiple paths). | 
| **SamplePointInGenerator** | `FVector` | Samples a single random point within the generator's defined base area. Useful for placing scattered ground cover. | 

### 3. Lifecycle Events

These are where you place your primary generation logic in Blueprint.

| Event Name | C++ Macro | Description | 
 | ----- | ----- | ----- | 
| **Event Pre Construct** | `virtual void PreConstructEvent() override` | The C++ base calls this. Implement the **"Event Pre Construct"** node in Blueprint. This is the **primary entry point** for all your generation logic (spawning, mesh creation) and runs automatically when the generator is placed or parameters are edited. | 
| **ConstructEvent** | `UFUNCTION(BlueprintImplementableEvent)` | The C++ base calls this. Implement the **"Event ConstructEvent"** node in Blueprint. Use this for logic that needs to run *after* the initial C++ construction but *before* the first Tick. | 

## 🛣️ AScriptableSpline (Path Generator)

Used for generating geometry along a single spline component (e.g., roads, walls).

### 1. Generation Functions

| Function Name | Return Type | Description | 
 | ----- | ----- | ----- | 
| **GeneratePartsAlongSpline** | `void` | Spawns meshes/actors/decals along the path at fixed or calculated intervals based on a list of `FGeneratablePart` definitions. | 
| **GeneratePartsOrthogonal** | `void` | Spawns meshes/actors/decals perpendicular to the spline path. Ideal for things like lampposts or safety barriers. | 
| **GenerateMeshAlongSpline** | `void` | Creates a surface mesh (using `ProceduralMeshComponent`) extruded along the spline, such as a road surface or path. | 

### 2. Editor Utility Functions

| Function Name | Return Type | Description | 
 | ----- | ----- | ----- | 
| **CreateResampledSpline** | `void` | Utility function to resample the internal spline points based on distance. Only callable in the Editor. | 

## 🏡 AScriptableBuilding (Building Generator)

Specializes in creating layered, volumetric structures based on a closed spline footprint.

### 1. Building Generation Functions

| Function Name | Return Type | Description | 
 | ----- | ----- | ----- | 
| **GenerateRoof** | `void` | Generates a roof mesh (e.g., flat, gabled) based on roof parameters (angle, height, material). | 
| **GenerateLayer** | `void` | Generates a horizontal layer of parts (like windows, doors, cladding) along the building's perimeter at a specified height. | 
| **GeneratePartsAlongEdges** | `void` | Spawns parts along the edges of the building's base perimeter. | 
| **GeneratePartsOnRoofAtHeight** | `void` | Spawns parts specifically on the *generated roof surface* at a certain height. | 
| **GenerateGableLayer** | `float` | Generates a layer on the triangular gable-end face of the roof. Returns the new height of the layer. | 
| **ToRoofAngle** | `float` | Helper function to calculate the required roof angle in degrees from width and height dimensions. | 

## 🔗 AScriptableConnectionMesh (Connection Generator)

Used to generate meshes or parts *between* two other generators (Primary and Secondary).

### 1. Generation Functions

| Function Name | Return Type | Description | 
 | ----- | ----- | ----- | 
| **GeneratePartsAlongSpline** | `void` | Spawns parts along the connection path, often interpolating rotation between the two connected generators. | 
| **GeneratePartsBetweenEndPoints** | `void` | Spawns parts linearly between the start/end points of the connection path. | 

### 2. Lifecycle Events

| Event Name | C++ Macro | Description | 
 | ----- | ----- | ----- | 
| **PreResampleEvent** | `UFUNCTION(BlueprintImplementableEvent)` | The C++ base calls this. Implement the **"Event PreResampleEvent"** node in Blueprint. This event fires *before* the generator calculates and resamples the internal spline path for the connection. Use this to modify generator parameters just before the connection geometry is finalized. | 

## 🔀 AScriptableJunction (Junction Generator)

Handles connecting multiple path generators (like roads) at an intersection point.

### 1. Utility Functions

| Function Name | Return Type | Description | 
 | ----- | ----- | ----- | 
| **ModifySplineDataToFitBetweenConnections** | `void` | Takes an existing `USplineComponent` and modifies its points and tangents to smoothly connect two `FGeneratorSnapInfo` points (e.g., two lanes entering the junction) using a calculated curve radius. | 
