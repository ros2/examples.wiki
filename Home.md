# Welcome to the ROS 2 examples wiki!

## How to setup the development environment?

First make sure you have the ROS apt repositories added to your system, if not:

```
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu trusty main" > /etc/apt/sources.list.d/ros-latest.list'
$ wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -
$ sudo apt-get update
```

Also get the osrf (gazebo) debian repository:

```
$ sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-latest.list'
$ wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
$ sudo apt-get update
```

Then if you don't already have it, get Dirk's `vcstool`:

```
$ sudo apt-get install python-vcstool
```

Create a workspace and clone all repos:
```
$ mkdir -p ~/ros2_ws/src
$ cd ~/ros2_ws
$ wget https://raw.githubusercontent.com/ros2/examples/master/ros2.repos
$ vcs import ~/ros2_ws/src < ros2.repos
```

Install Python3 EmPy package (custom packages which don't collide):
```
$ sudo apt-get update
$ sudo apt-get install python-empy python3-empy  # from packages.ros.org
```

Install RTI Connext Debian packages built by OSRF:
Download the three Debian packages of the latest release from https://github.com/osrf/ndds-5.1.0/releases (at least *ubuntu8*) and install them using `dpkg -i`.

Note, if you have trouble `wget`'ing those `.deb` files, remember you have to be logged in because it is a private repo for now.

Add the following line to you `.bashrc` file:
```
$ export RTI_LICENSE_FILE=path/to/rti_license.dat
```

Install PrismTech OpenSplice Debian package built by OSRF:
```
$ sudo apt-get update
$ sudo apt-get install libopensplice63  # from packages.osrfoundation.org
```

Add the following line to you `.bashrc` file:
```
$ export PTECH_LICENSE_FILE=path/to/prismtech.lic
```

Make sure you have pip:

```
$ sudo apt-get install python3-pip
```

Set up a Python 3 virtual environment:
```
$ pyvenv-3.4 --system-site-packages ~/ros2_ws/venv
$ . ~/ros2_ws/venv/bin/activate
```

Install Python packages (for now, soon happening as part of the *build*):
```
$ cd ~/ros2_ws/src/ament/ament_package
$ python3 setup.py install
$ cd ~/ros2_ws/src/osrf_pycommon
$ python3 setup.py install
$ cd ~/ros2_ws/src/ament/ament_tools
$ python3 setup.py install
```

Build the workspace:
```
$ cd ~/ros2_ws/
$ ament build
```