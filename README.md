# hunav_gazebo_harmonic_wrapper

**This is a work in progress version**

Wrapper to use [HuNavSim](https://github.com/robotics-upo/hunav_sim) with the simulator Gazebo Harmonic and ROS 2 Jazzy.

It is a port of [hunav_gazebo_fortress_wrapper](https://github.com/robotics-upo/hunav_gazebo_fortress_wrapper) (branch `v2.0`) to the Gazebo Harmonic API.

## Wrapper functioning

The wrapper is based on two components:

- The _hunav_gazebo_world_generator_ node. It is in charge of reading the simulation configuration parameters (human agents parameters) from the _hunav_loader_ node, and the base Gazebo world file. With these parameters, the node modifies the base world file and includes the indicated human agents and the Gazebo plugin to control them (HuNavSystemPlugin).

- The _HuNavSystemPlugin_ is a Gazebo system plugin in charge of interacting with the HuNavSim to control the human movements. This interaction is performed through ROS 2 services.

## Requirements

- Ubuntu 24.04
- ROS 2 Jazzy
- Gazebo Harmonic (gz-sim 8), through the ROS vendor packages `gz_sim_vendor` and `gz_plugin_vendor`
- `ros_gz_sim` (_sudo apt install ros-jazzy-ros-gz_)
- [hunav_sim](https://github.com/robotics-upo/hunav_sim) (branch `v2.0`), which needs:
  - [lightsfm](https://github.com/robotics-upo/lightsfm), installed from source. On a clean machine it needs Boost first (_sudo apt install libboost-dev_).
  - `people_msgs`, built from source if it is not released for your distro (branch `ros2` of [wg-perception/people](https://github.com/wg-perception/people)).

## Compilation

This is a ROS 2 package, so it must be placed inside a ROS 2 workspace next to `hunav_sim` and compiled through the regular colcon tool:

```sh
rosdep install --from-paths src --ignore-src -y
colcon build --packages-up-to hunav_gazebo_harmonic_wrapper
```

## Example launching

- Gazebo world of a café with a static actor (_Paco_) playing the role of the robot:

```sh
ros2 launch hunav_gazebo_harmonic_wrapper simulation_harmonic.launch.py
```

- The agents are defined in `scenarios/cafe_agents.yaml`. Another world and scenario can be selected with the launch arguments `environment_name` (a world file in _worlds_, without the extension) and `configuration_file` (a file in _scenarios_).

## Launch parameters

The plugin parameters are read as ROS 2 parameters by the _hunav_gazebo_world_generator_ node, which is in charge of adding the plugin to the Gazebo world file.

- `update_rate`. Update rate (Hz) of the plugin process.
- `robot_name`. Name of the Gazebo model corresponding to the robot that will be spawned.
- `use_gazebo_obs`. If True, the closest obstacle for each agent will be computed and added to the agent features (Default: True).
- `global_frame_to_publish`. Coordinate frame in which the pedestrian positions are provided.
- `use_navgoal_to_start`. Boolean to indicate whether the plugin must wait for the robot to receive a navigation goal to start the movement of the human agents (Default: False).
  - `navgoal_topic`. Name of the topic in which the robot navigation goal will be received. The message must be type _geometry_msgs/msg/PoseStamped_. This parameter is used only if the parameter `use_navgoal_to_start` is True. (Default: _/goal_pose_).
- `ignore_models`. List of the Gazebo models that must be ignored by the pedestrians, like the ground plane.
- `plugin_position`. Where the plugin is inserted: 0, world plugin (Default). 1 and 2 use the actor plugin, which is not built yet.

An example snippet of the HuNavSystemPlugin which is automatically inserted in the world file:

```xml
<plugin filename="libHuNavSystemPlugin.so" name="HuNavSystemPlugin">
    <update_rate>100.0</update_rate>
    <robot_name>robot</robot_name>
    <use_gazebo_obs>True</use_gazebo_obs>
    <global_frame_to_publish>map</global_frame_to_publish>
    <use_navgoal_to_start>false</use_navgoal_to_start>
    <navgoal_topic>goal_pose</navgoal_topic>
    <ignore_models>
    	<model>cafe</model>
        <model>ground_plane</model>
    </ignore_models>
</plugin>
```

## Changes from the Fortress wrapper

- Gazebo libraries through the Jazzy vendor packages, and C++17.
- `ign*` / `ignition::` names moved to `gz*` / `gz::`, and the Harmonic system plugin names in the generated world (`gz-sim-*-system`, render engine `ogre2`).
- The launch file adds the plugin to `GZ_SIM_SYSTEM_PLUGIN_PATH`, and its defaults point at the café world and scenario.
- The agents' requests to the agent manager are stamped with simulation time. With wall time, the agents walked off in a straight diagonal line.
- Package, files and plugins renamed from _fortress_ / _IGN_ to _harmonic_.

## Known limitations

- Only the world plugin (`HuNavSystemPlugin`) is built. The actor plugin (`HuNavActorPlugin`) is ported to the new names but not built, as in the Fortress wrapper.
- The world generator uses a fixed walking animation from Gazebo Fuel.
- Tested with the café example only: the agent walks between its goals with the walking animation. The agent behaviours near a moving robot and `hunav_evaluator` are not tested yet.
- `simulator: Gazebo Harmonic` in the scenario files needs a `hunav_sim` version that includes the "Gazebo Harmonic" simulator option.

## ToDos

- [ ] Fix the path to find the animation models and activate the change of animation.
- [ ] Prepare different environment with a robot navigating in ROS 2.
- [ ] Provide a container to deploy the system.
