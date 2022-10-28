# MAVS-ROS2 Camera Node

The camera node simulates a camera sensor and publishes an image message. It subscribes to the odometry output from one or more vehicle simulation nodes.

## Published and Subscribed Topics
### Subscriptions
* "odometry_true" (nav_msgs/Odometry): The true odometry of the vehicle the sensor is mounted to, published by the vehicle simulation node.
* "all_poses_pub" (geometry_msgs/PoseArray): The pose of every animated object in the scene.
### Publications
* "camera" (sensor_msgs/Image): The generated image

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

    mavs_camera = launch_ros.actions.Node(
        package='mavs-ros2',
        namespace='mavs',
        executable='mavs_camera_node',
        name='mavs_camera_node',
        parameters=[
            {'scene_file': scene_file},
             {'vehicle_files': [veh_file]},
            {'camera_type': "rgb"},
            {'num_horizontal_pix': 480},
            {'num_vertical_pix': 270},
            {'horizontal_pixel_plane_size': 0.006222},
            {'vertical_pixel_plane_size': 0.0035},
            {'focal_length': 0.0035},
            {'offset': [-10.0,0.0,1.0]},
            {'orientation': [1.0, 0.0, 0.0, 0.0]},
            {'render_shadows': True},
            {'display': True},
            {'update_rate_hz': 5.0},
            env_params
        ],
        output='screen',
        emulate_tty=True
    )

    return LaunchDescription([
        mavs_camera
    ])
```

The parameters that must be defined are:
* *scene_file*: The MAVS scene file to load, located in your mavs installation directory, mavs/data/scenes
* *vehicle_file*: The MAVS vehicle file to load, located in your mavs installation directory, mavs/data/vehicles/rp3d_vehicles
* *vehicle_files*: A list of ALL the vehicle files loaded in the total ROS simulation. This should equal the total number of vehicles if you are simulating multiple vehicles
* *env_params*: The environmental parameters for the simulation. These include:
    * *rain_rate*: The rain rate in mm/h
    * *snow_rate*: The snowfall rate in mm/h
* *offset*: The x-y-z offset of the sensor from the vehicle CG, in meters
* *orientation*: The relative orientation of the sensor to the vehicle, as a normalized quaternion.
* *display*: Set to true to display the sensor output to the screen
* *update_rate_hz*: Update rate of the sensor, typically 1-30 Hz for most AGV camera sensors.
* *camera_type*: Type of MAVS camera to be simulated. Options are:
    * "rgb": Standard digtial RGB camera
    * "rccb": Digital camera with Red-Clear-Clear-Blue color array filter
    * "fisheye": RGB camera with fisheye lens
    * "nir": Grayscale camera in the near-infrared (~1100 nm)
    * "lwir": Grayscale camera in the long wave infrared (9-14 microns)
* *render_shadows*: Set to "True" to render shadows, "False" to turn shadow rendering off. Turning shadows off will yield a slight performance improvement
* *num_horizontal_pix*: Number of pixels along the horizontal axis of the camera image plane
* *num_vertical_pix*: Number of pixels along the vertical axis of the camera image plane
* *horizontal_pixel_plane_size*: Physical dimension of the horizontal axis of the image plane, in meters
* *vertical_pixel_plane_size*: Physical dimension of the vertical axis of the image plane, in meters
* *focal_length*: Camera focal length, in meters