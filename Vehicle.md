# MAVS-ROS2 Vehicle Node

The vehicle node simulates a MAVS vehicle navigating in a simulated terrain. It publishes the true odometry of the vehicle a list of the pose of all animated bodies connected to the vehicles - typically the chassis and the wheels.

## Published and Subscribed Topics
### Subscriptions
* "cmd_vel" (geometry_msgs/Twist): The driving command for the vehicle, which should come from the autonomy software being used.
### Publications
* "odometry_true" (nav_msgs/Odometry): The true odometry of the vehicle the sensor is mounted to, published by the vehicle simulation node.
* "all_poses_pub" (geometry_msgs/PoseArray): The pose of every animated object in the scene.

## Launch and Parameters
The camera node can be created in a python script with the following commands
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

    mavs_vehicle = launch_ros.actions.Node(
        package='mavs-ros2',
        namespace='mavs',
        executable='mavs_vehicle_node',
        name='mavs_vehicle_node',
        parameters=[
            {'scene_file': scene_file},
            {'rp3d_vehicle_file': veh_file},
            {'soil_strength': 250.0},
            {'surface_type': "dry"},
            {'Initial_X_Position': 0.0},
            {'Initial_Y_Position': 0.0},
            {'Initial_Heading': 0.0},
            {'debug_camera': True},
            {'use_human_driver': True},
            env_params
        ],
        output='screen',
        emulate_tty=True
    )

    return LaunchDescription([
        mavs_vehicle
    ])
```

The parameters that must be defined are:
* *scene_file*: The MAVS scene file to load, located in your mavs installation directory, mavs/data/scenes
* *rp3d_vehicle_file*: The MAVS vehicle file to load, located in your mavs installation directory, mavs/data/vehicles/rp3d_vehicles
* *env_params*: The environmental parameters for the simulation. These include:
    * *rain_rate*: The rain rate in mm/h
    * *snow_rate*: The snowfall rate in mm/h
* *soil_strength*: The soil cone index, in PSI
* *surface_type*: The soil type. Options are:
    * "dry": A hard (non-deforming) dry surface (dry concrete)
    * "wet": A wet, slippery, non-deforming surface (wet concrete)
    * "ice": A non-deforming surfae with a thin layer of ice
    * "snow": A non-deforming surface with a thin layer of snow
    * "clay": A deformable clay soil with strength given by *soil_strenth*
    * "sand": A deformable sandy soil with strength given by *soil_strenth*
* *Initial_X_Position*: Start "x" position of the vehicle, in local ENU meters
* *Initial_Y_Position*: Start "y" position of the vehicle, in local ENU meters
* *Initial_Heading*: Starting heading of the vehicle, in radians north of east
* *debug_camera*: If "True", a debug rendering of the vehicle will be displayed
* *use_human_driver*: If "True", the *cmd_vel* message will be ignored and the vehicle will be driven with WASD inputs from the keyboard. If "True", the "debug_camera" must be turned on and highlighted to recieve driving inputs.