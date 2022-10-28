# MAVS-ROS2 Lidar Node

The lidar node simulates a lidar sensor and publishes a point cloud. It subscribes to the odometry output from one or more vehicle simulation nodes.

## Published and Subscribed Topics
### Subscriptions
* "odometry_true" (nav_msgs/Odometry): The true odometry of the vehicle the sensor is mounted to, published by the vehicle simulation node.
* "all_poses_pub" (geometry_msgs/PoseArray): The pose of every animated object in the scene.
### Publications
* "lidar" (sensor_msgs/PointCloud2): The generated lidar point cloud

## Launch and Parameters
The lidar node can be created in a python script with the following commands
```python
from launch import LaunchDescription
import launch_ros.actions
import launch.event_handlers
import launch.events

def generate_launch_description():
    # some "global" parameters
    scene_file = "cube_scene.json"
    veh_file = "mrzr4_tires_low_gear.json"

    env_params = {'env_params':
	        {"rain_rate": 10.0,
                "snow_rate": 0.0}
            }

    mavs_lidar = launch_ros.actions.Node(
            package='mavs-ros2',
            namespace='mavs',
            executable='mavs_lidar_node',
            name='mavs_lidar_node',
            parameters=[
                {'scene_file': scene_file},
                {'offset': [0.0,0.0,1.5]},
                {'orientation': [1.0, 0.0, 0.0, 0.0]},
                {'display': True},
                {'update_rate_hz': 10.0},
                {'vehicle_files': [veh_file]},
                {'lidar_type' : 'OS2'}, 
                {'register_points' : True},
                env_params
            ],
            output='screen',
            emulate_tty=True
        )

    return LaunchDescription([
        mavs_lidar
    ])
```

The parameters that must be defined are:
* *scene_file*: The MAVS scene file to load, located in your mavs installation directory, mavs/data/scenes
* *vehicle_file*: The MAVS vehicle file to load, located in your mavs installation directory, mavs/data/vehicles/rp3d_vehicles
* *env_params*: The environmental parameters for the simulation. These include:
    * *rain_rate*: The rain rate in mm/h
    * *snow_rate*: The snowfall rate in mm/h
* *offset*: The x-y-z offset of the sensor from the vehicle CG, in meters
* *orientation*: The relative orientation of the sensor to the vehicle, as a normalized quaternion.
* *display*: Set to true to display the sensor output to the screen
* *update_rate_hz*: Update rate of the sensor, typically 5-15 Hz for most lidar.
* *vehicle_files*: A list of ALL the vehicle files loaded in the total ROS simulation. This should equal the total number of vehicles if you are simulating multiple vehicles
* *lidar_type*: The model of lidar to simulate. Options are:
    * 'HDL-32E'
    * 'HDL-64E'
    * 'M8'
    * 'OS1'
    * 'OS1-16' 
    * 'OS2'
    * 'LMS-291'
    * 'VLP-16'
    * 'RS32
* *register_points*: Set to "True" to have the simulator automatically put the points into world coordinates. Set to false to leave the points in the sensor coordinate frame.