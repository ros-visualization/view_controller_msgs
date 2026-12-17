# view_controller_msgs [![ROS 1 CI](https://github.com/ros-visualization/view_controller_msgs/actions/workflows/ros_ci.yml/badge.svg?branch=noetic-devel)](https://github.com/ros-visualization/view_controller_msgs/actions/workflows/ros_ci.yml) 

Messages for ROS view controllers

## Overview

This package provides the messages necessary for controlling the
behaviour of the RViz view controller plugin provided by the
[rviz_animated_view_controller](https://index.ros.org/p/rviz_animated_view_controller)
package.

## Installation

This package has been released into Hydro and Indigo. Installation
through `apt-get` is easiest in most cases (note that installation of
[rviz_animated_view_controller](https://index.ros.org/p/rviz_animated_view_controller)
should install this package as a dependency automatically):

{ }}}} { }}}}

Systems for which no binary packages are available will have to build
from source. See the relevant tutorials for more information.

## Usage

See the `CameraTest`, `ControlsTest` and `SquareTest` Python
scripts installed in the packages directory for examples of how to use
the messages provided by this package.
