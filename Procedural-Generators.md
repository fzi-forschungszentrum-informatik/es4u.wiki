# 🗺️ Procedural Generators Plugin Home

The **Procedural Generators** plugin (part of the ES4U toolchain) is a powerful, editor-focused system designed to rapidly create complex, structured virtual worlds—particularly infrastructure like roads, buildings, and specialized areas—within Unreal Engine.

It operates on the principle of **Scriptable Generation**, where the creation logic is exposed to Blueprint for flexible, non-destructive editing and iteration directly within the editor.

---

## 🌟 Core Philosophy: Scriptable Generators

At the heart of the plugin is the `AScriptableGeneratorBase` class. All major actors inherit from this base, establishing a common interface for:

* **Placement and Snapping:** Defining connections between different generated elements (e.g., a road connecting to a junction).
* **Procedural Meshes:** Generating geometry at runtime using the included helper functions.
* **Area Definition:** Implementing functions to determine if a point is inside the generator's area (crucial for spawning foliage or restricting traffic flow).
* **Modularity:** Allowing generated elements to be replaced or modified by `AScriptableAreaModifier` actors.

---

## 🛠️ Key Generator Types

The plugin separates generation tasks into specialized scriptable actors:

### 1. AScriptableSpline & AScriptableConnectionMesh (Path Generation)

These are the primary components for drawing linear features like roads, sidewalks, or guard rails.

* **AScriptableSpline:** An extension of the standard Unreal Spline component, it serves as the foundation for **linear generation**.
    * **Features:** It provides methods to resample and manipulate the spline points and generates basic meshes along its length (see `GenerateMeshAlongSpline`).
    * **Primary Use:** Creating straight or curved road segments and general path geometry.
    * 

* **AScriptableConnectionMesh:** Handles the complex geometry when two linear generators meet or when a path needs to connect two specific points.
    * **Features:** Includes robust functions like `GeneratePartsAlongSpline` and `GeneratePartsBetweenEndPoints` to populate the connection with modular assets (e.g., street signs, barriers).
    * **Primary Use:** Creating clean transitions and filling gaps between larger path segments.

### 2. AScriptableJunction (Intersection Generation)

This actor is specialized for creating multi-road intersections.

* **Features:** Uses the `JunctionRoads` array to manage inputs from multiple road segments. Its main function is to calculate the curved geometry needed to connect these inputs seamlessly and generate the intersection surface mesh (controlled by `GenerateSurfaceMesh`).
* **Primary Use:** Creating road intersections, roundabouts, and other complex road connection points.
    * 

### 3. AScriptableConvexFill (Area Generation)

A specialized spline-based generator used to create convex, fillable areas.

* **Features:** Inherits from `AScriptableSpline` but adds logic to triangulate the area defined by the spline points into a surface mesh (controlled by `GenerateSurface`). It can also provide surface gradient information.
* **Primary Use:** Generating flat areas like parking lots, fields, or large plaza surfaces.

### 4. AScriptableBuilding (Structural Generation)

The core tool for rapidly generating buildings based on an outline.

* **Features:** Provides advanced Blueprint functions like `GeneratePartsAlongEdges` (for walls/windows) and `GeneratePartsOnRoofAtHeight` (for roof structures or details). It handles complex structural logic, including calculating roof angles and managing different layers (`GenerateGableLayer`).
* **Primary Use:** Creating parameterized, modular buildings from a simple footprint.
    * 

### 5. AScriptableAreaModifier (Non-Destructive Editing)

This component allows users to override or replace generated content in specific zones.

* **Role:** Acts as a boundary box that defines a region where the base generator's output should be changed. For example, a road generator might be set to use generic pavement, but an `AScriptableAreaModifier` placed over it could locally replace the pavement parts with cobblestones or a temporary construction texture.
* **Key Properties:** `ReplacementPartArray`, `PartsPolicy`, and `PartsRegex` define exactly *what* to replace and *with what*.

---

## 🌿 Foliage Generation System

Foliage spawning is separated into dedicated components and data assets for performance and configurability.

* **UFoliageBiomeData:** A `UDataAsset` that defines the types of foliage, their meshes, density, and scattering rules for a specific environmental Biome (e.g., "Forest," "Desert," or "Urban Park").
* **UFoliageGenerator:** An `UActorComponent` that can be attached to any generator (like a building or a road segment).
    * **Role:** Samples points within the attached generator's area and instantiates the foliage defined in the `Biome` data asset using Instanced Static Meshes (ISMs) for massive performance gains.
    * **Control:** Uses a `RandomSeed` and `GlobalDensityMultiplier` for variation and artistic control.