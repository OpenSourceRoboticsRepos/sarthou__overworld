# CLAUDE.md

## What this is

Overworld (Sarthou et al., "Overworld: Assessing the Geometry of the World for Human-Robot Interaction", RA-L 2023,
DOI 10.1109/LRA.2023.3238891): a ROS geometric situation-assessment component for HRI.
Perception modules (plugins) feed robot joint states, objects and humans into an internal 3D world (own OpenGL
renderer + NVIDIA PhysX 5.5 physics); per agent (robot and every perceived human) a `SituationAssessor` computes
visibility from the agent's sensor field of view (offscreen rendering), and symbolic facts (`isOnTopOf`,
`isInContainer`, `isInArea`, `isPerceiving`, `isLookingAt`, `hasInLeft/RightHand`, `has*HandMovingToward`) that
are written into the semantic knowledge base **Ontologenius** (one ontology instance per agent, theory of mind).
Entity descriptions (meshes, colours, body parts, sensors/FoV) come from the ontology. Repo HEAD (2025, v0.2.0
package, "update to ontologenius 0.4.6") is newer than the paper: the engine moved from Bullet to PhysX + OpenGL.

## Layout

- `CMakeLists.txt` (C++20, FetchContent of PhysX `106.4-physx-5.5.0`), `cmake/BuildROS1.cmake`,
  `cmake/BuildROS2.cmake`, `cmake/BuildCommon.cmake` (all targets). The main node uses ROS 1 APIs directly, so in
  practice ROS 1 (Noetic) is the supported build.
- `src/Engine/` (Common: URDF/mesh loaders, World; Graphics: GLFW window + OpenGL renderer, shaders in `shaders/`;
  Physics: PhysX), `src/Perception/` (managers, fusion, modules: `FakeObjectPerceptionModule`
  `/overworld/fake_objects_poses`, `FakeHumanPerceptionModule` `/overworld/fake_human_poses`,
  `JointStatePerceptionModule`, `StaticObjectsPerceptionModule`, `ObjAreasPerceptionModule`, ...),
  `src/Facts/` (`FactsCalculator`, `OntologeniusFactsPublisher`), `src/Senders/` (ROS services: poses, relations,
  approach points), `src/SituationAssessor.cpp`, `src/Nodes/` (`overworld_node`, `teleop`, `plugins`,
  `overworld_opengl`), `src/OntologeniusPlugins/ReasonerEgocentric.cpp`.
- `config/` (`tuto.yaml`, `config_test.yaml`, `config_example.yaml`, `env/adream*.yaml` static environment,
  `ontologenius.yaml` reasoner chain), `launch/` (ROS 1 XML launch files), `ontologies/` (ADREAM building,
  tutorial agents Eve/Steve), `models/` (meshes, `eve.urdf`, `pr2.urdf`), `docs/` (website + tutorials).

## Build / run (upstream)

```bash
# catkin workspace with ontologenius (>= 0.4.6), common_ground_ontology, overworld
sudo apt install -y libglm-dev libglfw3-dev
catkin_make
roslaunch overworld tuto_ontologenius.launch   # terminal 1
roslaunch overworld tuto_overworld.launch      # terminal 2 (opens a GLFW window per agent)
```

`overworld_node -c <config.yaml> [-n robot] [-s true|false (physics)] [-d debug] [-af 20] [-df 30]`.

## Docker (replication)

- `Dockerfile` (`ros:noetic-perception-focal`, two stages): `deps` installs apt deps (glm, glfw3 + libxrandr-dev,
  assimp, freetype, tinyxml/tinyxml2, Xvfb + Mesa, fonts-open-sans, ROS tf2/robot_state_publisher/...), clones
  Ontologenius `v0.4.6`, common_ground_ontology (pinned commit) and a shallow PhysX `106.4-physx-5.5.0` in
  `/opt/physx`; the final stage copies the package (not `docker/`, so demo-script edits keep the build cached) plus
  `docs/images/overworld_light.png` (window icon, loaded at run time; missing file = segfault), applies
  `docker/overworld_aabb.patch`, and runs `catkin_make -j3 -DCMAKE_BUILD_TYPE=Release
  -DFETCHCONTENT_SOURCE_DIR_PHYSX=/opt/physx -DCMAKE_CXX_FLAGS=-Wno-volatile`. Runs as user `owds`.
- Compiler: focal gcc 9 (`-std=gnu++2a`). gcc 10 fails: its C++20 libstdc++ removes `std::allocator::pointer`, used by
  Boost 1.71 signals2 (ROS 1 `tf`). PhysX builds with `-Werror`; `-Wno-volatile` silences the C++20 deprecation.
- `docker/overworld_aabb.patch` fixes two bugs of the PhysX engine port: `Entity::setAabb` is never called, so
  `isOnTopOf` / `isInContainer` can never be produced (now refreshed from `world.getAABB` in
  `SituationAssessor` before `computeObjectsFacts`); `Actor::getLocalAABB` starts from an uninitialised `PxBounds3`.
- `docker/demo.launch`: Eve URDF + `joint_state_publisher` + `robot_state_publisher` + static `map->base_link`,
  `ontologenius_multi --root eve` (no GUI) with the tutorial ontologies, `overworld_node -c config/tuto.yaml -s false`.
- `docker/run_demo.sh` (default CMD): Xvfb (Mesa llvmpipe) + the launch file, waits for Overworld to subscribe, runs
  `docker/check_facts.py`, prints Overworld's `[ADD]`/`[DELETE]` fact log and `[demo] RESULT: PASS|FAIL`. Outputs
  (logs, `facts.json`) in `$OWDS_DEMO_OUT` (default: a new temp dir).
- `docker/check_facts.py`: declares `table_1` (LowTable), `mug_1`, `mug_2` (Mug) in Ontologenius, publishes them
  (mug_1 on the table, mug_2 on the floor) and the human Steve (head in optical convention, z forward, facing Eve)
  for 20 s, then checks `mug_1 isOnTopOf table_1`, no `isOnTopOf` for table_1 / mug_2, `eve_eye isPerceiving
  steve`, `steve_eye isPerceiving eve`, `steve isLookingAt mug_1` (from Steve's rendered segmentation view).
- Gotchas: the CG class `Cube` points to a missing `meshes/furnitures/cube.stl` (segfault in PhysX shape setup);
  robot hands are never checked for `hasIn*Hand` (humans only); the Python feeder may drop the first messages, so
  types are re-sent until `getUp` shows them; tiny (< 8 cm) stacked objects get `isOnTopOf` in both directions.

```bash
docker build --progress=plain -t osrr/sarthou__overworld:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void -e ROS_DOMAIN_ID=80 osrr/sarthou__overworld:demo
```
