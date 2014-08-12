# Welcome to the ROS 2 examples wiki!

## How to setup the development environment?

First make sure you have the ROS apt repositories added to your system, if not:

```
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -cs` main" > /etc/apt/sources.list.d/ros-latest.list'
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

## Integration with Sublime Text 3

You might want to use the sublime package to integrate with the ament build system: https://github.com/ament/sublime-ament

## Troubleshooting

---

If you have trouble setting up a virtual environment
(for example with [this error](https://bugs.launchpad.net/ubuntu/+source/python3.4/+bug/1290847)),
try with the option `--without-pip`.
If that works, then install pip after sourcing the `activate` script for the virtual environment by downloading the tarball from pypi:

https://pypi.python.org/pypi/pip

---

If you get this:

```
Generating: /tmp/ament_build_pkg/build/std_msgs/rosidl_typesupport_connext_cpp/std_msgs/dds_connext/Int32_.h/cpp
/usr/bin/rtiddsgen2: 3: exec: java: not found
Traceback (most recent call last):
  File "/tmp/ament_build_pkg/install/share/rosidl_typesupport_connext_cpp/cmake/../../../lib/rosidl_typesupport_connext_cpp/rosidl_typesupport_connext_cpp", line 62, in <module>
    sys.exit(main())
  File "/tmp/ament_build_pkg/install/share/rosidl_typesupport_connext_cpp/cmake/../../../lib/rosidl_typesupport_connext_cpp/rosidl_typesupport_connext_cpp", line 48, in main
    args.idl_pp,
  File "/tmp/ament_build_pkg/install/lib/python3/dist-packages/rosidl_typesupport_connext_cpp/__init__.py", line 41, in generate_dds_connext_cpp
    subprocess.check_call(cmd)
  File "/usr/lib/python3.4/subprocess.py", line 557, in check_call
    raise CalledProcessError(retcode, cmd)
subprocess.CalledProcessError: Command '['/usr/bin/rtiddsgen2', '-d', '/tmp/ament_build_pkg/build/std_msgs/rosidl_typesupport_connext_cpp/std_msgs/dds_connext', '-language', 'C++', '-namespace', '-replace', '/tmp/ament_build_pkg/build/std_msgs/rosidl_generator_dds_idl/std_msgs/dds_connext/Int32_.idl']' returned non-zero exit status 127
make[2]: *** [rosidl_typesupport_connext_cpp/std_msgs/dds_connext/Int32_.h] Error 1
make[1]: *** [CMakeFiles/std_msgs__dds_connext_cpp.dir/all] Error 2
make: *** [all] Error 2
```

Try installing the jre:

```
$ sudo apt-get install openjdk-7-jre
```

#### Indigo installation issue

```bash
...
Linking CXX executable userland
/usr/bin/cmake -E cmake_link_script CMakeFiles/userland.dir/link.txt --verbose=1
/usr/bin/c++   -std=c++0x -Wall    CMakeFiles/userland.dir/src/main.cpp.o  -o userland -rdynamic /tmp/ament_build_pkg/install/lib/libros_middleware_connext_cpp.so -ldl -lpthread /opt/ros/indigo/lib/libroscpp_serialization.so /opt/ros/indigo/lib/librostime.so -lboost_date_time /opt/ros/indigo/lib/libcpp_common.so -lboost_system -lboost_thread -lpthread -lconsole_bridge /opt/ros/indigo/lib/libroscpp_serialization.so /opt/ros/indigo/lib/librostime.so -lboost_date_time /opt/ros/indigo/lib/libcpp_common.so -lboost_system -lboost_thread -lconsole_bridge -Wl,-rpath,/tmp/ament_build_pkg/install/lib:/opt/ros/indigo/lib 
CMakeFiles/userland.dir/src/main.cpp.o: In function `rosidl_generator_cpp::MessageTypeSupportHandle const& ros_middleware_interface::get_type_support_handle<std_msgs::Int32_<std::allocator<void> > >()':
main.cpp:(.text._ZN24ros_middleware_interface23get_type_support_handleIN8std_msgs6Int32_ISaIvEEEEERKN20rosidl_generator_cpp24MessageTypeSupportHandleEv[_ZN24ros_middleware_interface23get_type_support_handleIN8std_msgs6Int32_ISaIvEEEEERKN20rosidl_generator_cpp24MessageTypeSupportHandleEv]+0x5): undefined reference to `rosidl_generator_cpp::MessageTypeSupportHandle const& ros_middleware_connext_cpp::get_type_support_handle<std_msgs::Int32_<std::allocator<void> > >()'
collect2: error: ld returned 1 exit status
make[2]: *** [userland] Error 1
make[2]: Leaving directory `/tmp/ament_build_pkg/build/userland'
make[1]: *** [CMakeFiles/userland.dir/all] Error 2
make[1]: Leaving directory `/tmp/ament_build_pkg/build/userland'
make: *** [all] Error 2

```

Apparently this is caused by a conflict with Indigo's installation. To bypass it, make sure the ` /opt/ros/indigo/setup.bash` is not sourced.

**Update: It seems that it's because package `std_msgs` has the same name. Unsetting the environmental variable `CMAKE_PREFIX_PATH` should do it as well**