
# 🚦 TrafficLights Plugin Home

The **TrafficLights** plugin is the core system within ES4U for defining, controlling, and simulating complex traffic signal infrastructure within Unreal Engine. It allows users to set up everything from simple timed lights to complex, dynamically controlled intersections used in V2X simulations.

---

## 🏗️ Architecture Overview

The plugin follows a hierarchical structure to separate the logic (timing and phasing) from the physical assets (the light heads and poles).

The main components are:

1.  **ATrafficLightSystem** (The Intersection Controller)
2.  **ASignalGroup** (The Phasing Logic Unit)
3.  **ATrafficLightBase** (The Individual Light Head)



### 1. ATrafficLightSystem (The Intersection Controller)

This actor is the central hub for a single intersection.

* **Role:** Orchestrates the timing and sequence of the traffic light phases.
* **Key Properties:**
    * `SignalGroups`: A list of `ASignalGroup` actors that belong to this intersection.
    * `GroupSwitchDelay`: The time delay (e.g., Yellow Light duration) used when transitioning between different signal groups.
* **Control:** Implements the core sequencing logic, allowing it to cycle through signal groups automatically or respond to external control requests (e.g., from V2X systems).

### 2. ASignalGroup (The Phasing Logic Unit)

A Signal Group represents a set of movements (lanes) that share the same light state (e.g., all lanes turning left simultaneously, or all straight-through lanes).

* **Role:** Controls the state (Red, Yellow, Green, etc.) for a specific set of traffic lights. It manages its own internal timer for the "Green" duration.
* **Key Properties:**
    * `GroupStates`: Defines the possible states the group can be in (e.g., State 0: Green, State 1: Yellow, State 2: Red).
    * `DefaultGreenTime`: The standard duration for the green phase.
    * `RequestGreenTime`: The duration to use when the green phase is requested by an external system (V2X).
    * `NextState()`/`SetState()`: Blueprint Callable functions to manually or programmatically change the light state.
* **Events:** Exposes the `FCFOnSignalStateChange` delegate, allowing other Blueprint or C++ actors to react when the signal's state changes.

### 3. ATrafficLightBase (The Individual Light Head)

This is the physical manifestation of a single traffic light unit (the actor you place in the world).

* **Role:** Visually represents the signal status by switching material colors (Red, Yellow, Green). It registers itself with an `ASignalGroup` to receive state updates.
* **Key Properties:**
    * `SigGroup`: A reference to the parent `ASignalGroup` that controls its state.
    * `LightStates`: Defines the mapping between the numeric signal group state and the actual color and intensity of the light materials.
    * `LightMesh`, `HasBrackets`, `HasShell`: Properties for configuring the physical appearance of the light head.

### 4. ATrafficLightAssembly

Used for convenience in the editor to arrange multiple light heads on a single pole or gantry.

* **Role:** Simplifies the placement and configuration of clusters of `ATrafficLightBase` actors.
* **Key Properties:** Contains an array of light configurations, allowing you to quickly construct a standard traffic light pole setup.

### 5. ATrafficLightNavMeshObstacle (AI Integration)

This specialized actor links the traffic light state to the Unreal Engine's AI Navigation System.

* **Role:** Dynamically blocks the NavMesh (preventing AI agents like cars/pedestrians from pathing through) when the signal group is in a stop state (e.g., Red).
* **Key Properties:**
    * `SigGroup`: The group to monitor.
    * `GreenState`: The state index of the signal group that indicates traffic is allowed to pass. If the group is *not* in this state, the NavMesh will be obstructed.

---

## 🛠️ Typical Setup Workflow

1.  **Place the System:** Place an `ATrafficLightSystem` actor in the center of your intersection.
2.  **Define Groups:** Create multiple `ASignalGroup` actors and add them to the `TrafficLightSystem`'s `SignalGroups` array. Each group controls one stream of traffic (e.g., Northbound Straight, Southbound Left Turn).
3.  **Build Lights:** Use the `ATrafficLightAssembly` to quickly place physical light heads (`ATrafficLightBase` actors) at the intersection corners.
4.  **Connect Lights:** For each `ATrafficLightBase` actor, assign its `SigGroup` property to the corresponding `ASignalGroup` actor it should listen to.
5.  **Block NavMesh (Optional):** Place `ATrafficLightNavMeshObstacle` actors in the paths controlled by each group, linking them to the respective `ASignalGroup` to ensure AI agents respect the signal state.