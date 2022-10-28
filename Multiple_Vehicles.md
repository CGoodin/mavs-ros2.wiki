# Launching Multiple Simulated Vehicles

MAVS-ROS2 can be used to simulate multiple vehicles by putting each vehicle in its own namespace. In order for each vehicle to have all vehicles in the simulation, the *mavs_pose_aggregator* node must also be launched. It subscribes to all the vehicle and animation pose information being published by [each vehicle simulation node](wiki/Vehicle), combines this information into a single PoseArray message, and republishes it.

## Subscriptions
The pose aggregator will subscribe to a PoseArray message from each vehicle simulation node. It expects the messages to be in a numbered namespace. For example, in a simulation with three vehicle nodes, the pose aggregator node will create three subscriptions to "mavs000/anim_poses", "mavs001/anim_poses", and "mavs002/anim_poses". 

### Publications
All poses will be combined into a single pose array message on the topic "all_poses_pub". The poses will be ordered numerically according to the namespaces.

### Launching
An example of creating a pose aggregator node is shown below.
```python
    mavs_aggregator = launch_ros.actions.Node(
        package='mavs-ros2',
        namespace='mavs',
        executable='mavs_pose_aggregator_node',
        name='mavs_aggregator_node',
        parameters=[
                {'num_vehicles': 1}
            ],
        remappings=[
                (('/mavs000/anim_poses'), '/mavs/anim_poses')
            ],
        output='screen',
        emulate_tty=True
    )
```
In the example above, only one vehicle is being simulated, and it is the namespace "mavs", so the expected "mavs000/anim_poses" topic was remapped to "mavs/anim_poses".