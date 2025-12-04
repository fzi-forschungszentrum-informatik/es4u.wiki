# EnvSim: Functional Overview and Architecture

## ⚙️ Architectural Core

The EnvSim plugin is designed around three tightly integrated systems: the **Navigable Network**, the **Traffic Control System**, and **Dynamic Agents**. At its heart is the `ANavigatableNetwork`, which acts as the centralized graph for all routing and interaction.

### 1. The Navigable Network Pipeline

The road network is built through a generative, modular process to create a fully connected graph suitable for autonomous agent routing.

**1.1. Street Definition (`AStreet` & `ADirectionalTrack`)**
* **`AStreet`** serves as the primary road segment actor, inheriting from `AScriptableSpline`. Its core function is to generate and manage directional tracks based on user-defined data structures: `ForwardSegments` and `BackwardSegments`.
* Each segment defines a type of **`ADirectionalTrack`** (which inherits from `ANavigatableTrack`). Tracks are the actual navigable paths that vehicles and agents utilize.
* **`UNavigationClass`** (a `UDataAsset`) is assigned to each track (e.g., Car Lane, Bicycle Track). This asset defines track properties and, critically, enables filtering during pathfinding and traffic control.

**1.2. Connectivity & Graph Generation (`AStreetJunction` & `ANavigatableNetwork`)**
* **`AStreetJunction`** (derived from `AScriptableJunction`) is placed at intersections. Its key runtime function is **connecting tracks**. During construction, it uses the `connectTracks` logic to establish links between tracks coming from different streets, thereby forming the topological graph.
* **`ANavigatableNetwork`** is the singleton manager for the simulation space. It registers every `ANavigatableTrack` and `ANavigatableNetworkEvent`, building and maintaining the connectivity graph.
    * **Routing:** The primary functional interface is **`FindPathBetweenPoints(FGeneratorSnapInfo p0, FGeneratorSnapInfo p1)`**. This method executes an A\*-like search over the connected tracks to return a sequence of `NetworkNode`s and `AScriptableGeneratorBase*` (tracks/junctions) that the agent must traverse.



---

### 2. Dynamic Traffic Control System

Traffic management operates via a controller hierarchy, utilizing network events to enforce traffic rules. This system relies on the **TrafficLights** dependency plugin.

**2.1. Intersection Controller (`UIntersectionController`)**
* This is the base class for handling agent-network interactions at complex junctions.
* **Events and Tracks:** It manages collections of `ANavigatableNetworkEvent` (e.g., stop lines) and the intersecting `ANavigatableTrack`s, mapping them via `eventTrackMap` and `trackIntersectionMap`.
* **Flow Control:** When an `ADynamicVehicle` approaches an event, it calls **`RequestPass(event, vehicle)`** on the controller. The controller determines if the agent is allowed to proceed.
* **State Tracking:** It uses maps like `trackOccupied` (to track if a track is blocked) and `waitingVehicleMap` (to queue vehicles) to manage the state of the intersection.

**2.2. Traffic Light Implementation (`UTrafficLightIntersectionController`)**
* This specific controller implements timed or dynamic traffic light logic.
* It organizes tracks and events into **`FIntersectionGroup`** structures.
* It orchestrates the state changes of **`ASignalGroup`** actors (from the **TrafficLights** plugin) based on switch delays and predefined light phases.
* **Event Handling:** When a light turns red, the associated `ANavigatableNetworkEvent` is activated, causing vehicles to stop. When green, the event is freed, triggering waiting vehicles to call `OnFreeEvent` and proceed.



---

### 3. Dynamic Agent Behavior (`ADynamicVehicle`)

`ADynamicVehicle` is the actor class designed for simulation agents (e.g., autonomous cars, trucks).

**3.1. Movement and Control**
* **Properties:** Exposes core physics parameters: `MaxAcceleration`, `MaxDeceleration`, and its current speed, `CurrentVelocityMS`. These properties are intended to be consumed by an external high-level control component (e.g., a path-following AI) which drives the vehicle's movement in `Tick(float DeltaTime)`.
* **LOD Management:** Implements performance optimization through the event **`OnLoadLOD(int level)`**. This event is designed to be implemented in Blueprints to dynamically switch visual and collision meshes based on distance or other triggers (`maxLODlevel`, `currentLODLevel`).

**3.2. Utility and Linking**
* **`LinkToVehicle(ADynamicVehicle* vehicle)`:** Establishes a relationship for articulated vehicles (e.g., trailers) or car trains, managed internally by the `linkedVehicles` set.
* **`MoveDoorsByType(int doorType)`:** Provides a standardized interface for interacting with vehicle component states, such as opening or closing doors, based on a simple integer type ID.

---

## 🔗 Core Concepts Reference (Header File Directory)

| Class/Component | Core Functionality | Key Properties/Methods |
| :--- | :--- | :--- |
| `ANavigatableNetwork` | **Central Routing Graph:** Singleton manager that registers all tracks and events and executes pathfinding searches. | `FindPathBetweenPoints`, `RegisterAgentInNetwork` |
| `AStreet` | **Geometry Generation:** Primary actor defining a road segment, generating tracks based on user-defined segments. | `ForwardSegments`, `BackwardSegments`, `GetGeneratedTracks` |
| `AStreetJunction` | **Network Builder:** Placed at intersections, responsible for connecting directional tracks from different streets to form the graph. | `connectTracks`, `getDirectionalTracksByNavClass` |
| `ADirectionalTrack` | **Road Segment Generator:** Intermediate actor within `AStreet` that generates single-direction tracks based on a segment definition. | `NavClass`, `GetGeneratedTracks` |
| `ANavigatableTrack` | **Base Navigable Path:** The base class for all actors that represent a navigable path within the network structure. | `NavClass`, `NetworkPart` |
| `UNavigationClass` | **Path Filter Data:** A `UDataAsset` used to classify tracks (e.g., car, bike, curb) for filtering during routing and traffic grouping. | `GroupTracksForTrafficLight` |
| `ADynamicVehicle` | **Simulated Agent:** The base actor for all vehicles, exposing physics and control parameters for external AI components. | `CurrentVelocityMS`, `LinkToVehicle`, `OnLoadLOD` |
| `UIntersectionController` | **Flow Logic Base:** Component attached to a junction that handles all agent-network interaction requests (`RequestPass`). | `RequestPass`, `trackOccupied`, `waitingVehicleMap` |
| `UTrafficLightIntersectionController` | **Traffic Signal Manager:** Implements timed or dynamic logic for traffic lights, organizing and controlling `ASignalGroup` actors. | `IntersectionGroups`, `SignalGroupSwitchDelay` |
| `AIntersectionTrafficLightAssembly` | **Traffic Light Model Linker:** Links a physical traffic light actor (assembly) to a specific `AStreetJunction` and its controller. | `Junction`, `LightSignalGroupIDs` |