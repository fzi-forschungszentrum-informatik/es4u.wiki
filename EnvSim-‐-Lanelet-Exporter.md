# Lanelet Exporter

## What it does
- Exports spline-based road networks (lanes) stored in `ANavigatableNetwork` to a Lanelet2-compatible `.osm` file (XML 0.6).
- Samples each navigatable track’s lane boundaries in **double precision**, converts them to geographic coordinates, and writes Lanelet relations with left/right ways.
- Designed to be triggered from Blueprint/C++ via `ULaneletExporter::ExportLaneletFromNetwork`.

## Pipeline
1) **Collect tracks**: Iterates `networkParts` of the provided `ANavigatableNetwork` and gathers `ANavigatableTrack` instances that are traversable.
2) **Sample boundaries**: Calls `AScriptableSpline::SampleLaneBoundariesPrecise` on each track to get centerline-aligned left/right polylines using robust tangent-based offsets; falls back to default widths if none are authored.
3) **Coordinate conversion**: Uses embedded UTM (WGS84, zone 32) helpers to convert Unreal centimeters to lat/lon in double precision. Y is flipped (`+Y` is right in Unreal) before the conversion.
4) **Lanelet assembly**:
   - Creates XML nodes for every sampled point (12 decimal digits).
   - Builds two ways: left boundary forward, right boundary reversed (Lanelet convention).
   - Adds a relation tagged `type=lanelet`, `subtype=road`, `location=urban`, and `lane_id` = track name.
5) **Write file**: Saves to `<OutputDirectory>/<FileName>.osm`, defaulting to `C:/Output/lanelet_export.osm`.

## Inputs
- `Network`: `ANavigatableNetwork*` to export.
- `SampleDistanceMeters`: spacing of samples along each lane centerline (e.g., 0.5).
- `ReferenceLatitude`, `ReferenceLongitude`: geographic reference for the UTM projection (degrees).
- `OutputDirectory`, `FileName`: optional overrides; `.osm` extension is added if missing.

## Integration in EnvSim
- Public API: `Plugins/EnvSim/Source/EnvSim/Public/Export/LaneletExporter.h` (`ULaneletExporter`).
- Implementation: `Plugins/EnvSim/Source/EnvSim/Private/Export/LaneletExporter.cpp` (contains embedded geo/UTM helpers; no dependency on `V2XReplayManager`).
- Build: `EnvSim.Build.cs` lists `Public/Export` and `Private/Export` include paths; no extra module dependency required.

## Development notes
- Addressed earlier issues (mirrored axes, missing right boundaries, saw-tooth artifacts) by:
  - Flipping Y on export, mirroring Lanelet right-way order, and sampling boundaries via tangents instead of rotation matrices.
  - Promoting geometry and geo-conversion math to double precision.
- Lane width is derived from `BoundsExtendsLR`; if unset, it mirrors the available side or falls back to 1.5 m half-width per side.

## Usage tips
- Ensure tracks are registered in the target `ANavigatableNetwork`.
- Choose a small `SampleDistanceMeters` for tight curves (e.g., 0.25–0.5 m) to avoid aliasing.
- Set the reference lat/lon near the map to minimize projection distortion.
- When using from the editor, expose `ExportLaneletFromNetwork` via a Blueprint utility/Editor Utility Widget for convenience.
- Run the exporter during PIE or simulation after a small delay (>1s) to have a populated network.

## Extending
- Add semantic tags (speed limits, turn directions, traffic lights) to the relation or ways as needed.
- Emit junctions and regulatory elements if your pipeline requires them.
- Add bounds output if consumers expect `<bounds>` in the OSM header.
