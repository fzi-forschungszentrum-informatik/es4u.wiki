# ES4U Wiki Home: Environment Simulator for Unreal

ES4U (Environment Simulator for Unreal) is a comprehensive, open-source framework built on **Unreal Engine 5.3+** for creating, simulating, and interacting with realistic virtual environments, with a focus on autonomous driving, traffic analysis, and digital twin applications.

The ES4U framework is composed of three interconnected Unreal Engine plugins, designed to give users granular control over procedural content generation, traffic infrastructure, and vehicle simulation.

---

## 🏗️ The ES4U Framework: Core Plugins

The project's functionality is modularized into three distinct plugins. **EnvSim** acts as the core orchestration layer, building upon the capabilities provided by the other two.

| Plugin | Core Functionality | Dependencies | Description |
| :--- | :--- | :--- | :--- |
| **[Procedural Generators](ProceduralGenerators)** | Surface & Asset Generation | None | Provides a suite of complex tools for procedurally generating road surfaces, terrains, and placing assets directly inside the Unreal Editor. This is the foundation for building large-scale, detailed environments quickly. |
| **[TrafficLights](TrafficLights)** | Traffic Control & Simulation | None | Manages the creation, placement, and simulation of sophisticated traffic light systems. This includes configurable phases and cycle times, crucial for realistic traffic flow modeling. |
| **[EnvSim](EnvSim)** | Environment Simulation Core | **Procedural Generators**, **TrafficLights** | The central plugin for building and running full simulations. It utilizes the generated street network and the traffic light logic to simulate dynamic elements like cars, trains, and pedestrians, serving as the Digital Twin foundation. |

---

## 🚀 Getting Started

To start using ES4U, you will need a project compatible with **Unreal Engine 5.3+** that is configured for **C++** development.

1.  **Clone the Repository:** Clone the ES4U repository into the `Plugins` folder of your Unreal Engine project.
2.  **Enable Plugins:** Ensure all three plugins (`EnvSim`, `ProceduralGenerators`, and `TrafficLights`) are enabled in your Unreal Project settings.
3.  **Rebuild Project:** Rebuild your C++ project to compile the plugins.

---

## 🗺️ Plugin Deep Dive

### 1. [[Procedural Generators]]

This toolset is focused on creating the physical environment mesh and spatial data.

* **Road Network Generation:** Tools for defining complex road layouts and instantly generating the necessary geometry and colliders.
* **Asset Placement:** Tools for procedurally scattering environmental assets (e.g., trees, lampposts, buildings) based on predefined rules and generated surfaces.
* **Editor Integration:** All tools are designed for in-editor use, providing immediate visual feedback during the design process.

### 2. [[TrafficLights]]

This plugin handles all aspects of signalized intersections, allowing for sophisticated control systems.

* **Traffic Signal Design:** Components for setting up standard traffic light heads, pedestrian signals, and sign configurations.
* **Phasing Logic:** Define intricate cycle plans and signal group logic for realistic intersection operation.

### 3. [[EnvSim]]

The heart of the ES4U framework, bringing the environment to life for simulation and Digital Twin applications.

* **Dynamic Entity Management:** Tools for spawning, controlling, and tracking simulated agents (cars, buses, trains, etc.).
* **Real-time Data Interface:** Provides the unified interface discussed in the research paper for importing real-world traffic participant detections for resimulation and analysis.
* **Digital Twin Integration:** Facilitates the bilateral connection between the virtual environment and real-world data sources (like the TAF-BW Test Area), enabling accurate scenario replication and analysis.

---

## 📚 Publications and Resources

ES4U is a result of research into advanced transportation systems and digital twin technology.

* **Project Page:** [https://digit4taf-bw.fzi.de](https://digit4taf-bw.fzi.de)
* **Paper Citation:** If you use ES4U in your research, please cite our corresponding paper:

```bibTeX
@misc{zipfl2025digit4tafbridgingphysical,
      title={DigiT4TAF -- Bridging Physical and Digital Worlds for Future Transportation Systems}, 
      author={Maximilian Zipfl and Pascal Zwick and Patrick Schulz and Marc Rene Zofka and Albert Schotschneider and Helen Gremmelmaier and Nikolai Polley and Ferdinand Mütsch and Kevin Simon and Fabian Gottselig and Michael Frey and Sergio Marschall and Akim Stark and Maximilian Müller and Marek Wehmer and Mihai Kocsis and Dominic Waldenmayer and Florian Schnepf and Erik Heinrich and Sabrina Pletz and Matthias Kölle and Karin Langbein-Euchner and Alexander Viehl and Raoul Zöllner and J. Marius Zöllner},
      year={2025},
      eprint={2507.02400},
      archivePrefix={arXiv},
      primaryClass={cs.RO},
      url={[https://arxiv.org/abs/2507.02400](https://arxiv.org/abs/2507.02400)}, 
}
```

* **Support:** For technical inquiries, please visit our support page: [https://digit4taf-bw.fzi.de](https://digit4taf-bw.fzi.de)