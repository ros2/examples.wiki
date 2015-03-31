## ROS 2.0 setup on Windows

This guide is about how to setup a development environment for ROS2 on Windows.

### Prerequisites

First you'll need Windows 8.1 and Visual Studio 14.0 2015 installed.

### Install Chocolatey

Chocolatey is a package manager for Windows, install it by follow their installation instructions:

https://chocolatey.org/

You'll use Chocolatey to install some other developer tools.

### Installing Build Tools

Press the windows key and type `visual studio tools`, which should find a folder called "Visual Studio Tools".

In that folder there will be a shortcut called "VS2015 x64 Native Tools Command Prompt".
Right click on this shortcut and select "Run as administrator".
This will open a cmd prompt with the Visual Studio tools on the `PATH` and running as administrator's permissions.

Anytime you are doing anything you should use this command prompt so that, for example, cmake can find the C compiler and commands like `msbuild` are on the `PATH`.

It is probably worth right clicking on the shortcut, selecting properties, then advanced and checking the run as administrator box so that it always opens as administrator.
Then you can right click it again and say pin to taskbar so it's easy to get to.

Next we can actually install some dependencies.

First install git:

```
> choco install -y git
```

Then Python 3:

```
> choco install -y python
```

Also install CMake:

```
> choco install -y cmake
```

You may need to close the cmd prompt and open a new one, but at this point you should be able to run `git`, `python`, and `cmake`.

### Installing Developer Tools

Now we are ready to install some our tools that we use to help in developing ROS 2, but first we need to put Python's `Scripts` folder on the path.
We need to do this so that installed python packages with scripts can be run directly from the prompt.

So, push the windows key and type `environment`, then select "Edit the system environment variables".
Then select the "Environment Variables..." button and edit the entry for the `PATH` under the "system environment variable", adding `C:\tools\python\Scripts;` to the end.
You might need to open a new cmd prompt for this to take effect.

Now we can actually install those tools, start with `vcstool`:

```
> pip install vcstool
```

You can test it out by just running `vcs` (you should be able to do this in the same cmd prompt).

Also, you should install wget:

```
> choco install -y wget
```

NOTE: as of 20150323, wget can't be installed through Chocolatey. You'll need to manually download a version of wget for Windows (e.g. https://code.google.com/p/osspack32/downloads/detail?name=wget-1.14.exe&can=2&q=)

### Getting the Source Code

Now that we have the development tools we can get the ROS 2 source code.

First setup a development folder, I use `C:\dev\ros2`:

```
> md \dev\ros2\src
> cd \dev\ros2
```

Get the `ros2.repos` file which defines the repositories to clone from:

```
> wget https://raw.githubusercontent.com/ros2/examples/master/ros2.repos --no-check-certificate
```

Next you can use `vcs` to import the repositories listed in the `ros2.repos` file:

```
> vcs import src < ros2.repos
```

### Getting a DDS Vendor

You'll also need a DDS Vendor available for ROS to build against.
There is support for PrismTech's OpenSplice as well as RTI's Connext DDS.

#### OpenSplice

In this example I'll use PrismTech's OpenSplice, so go to their website and login to download their Windows binary for 64-bit and Visual Studio 2013:

http://www.prismtech.com/dds-community/software-downloads

Once you've downloaded their archive, extract it somewhere, I'll extract mine to `C:\dev\opensplice`.

Also, for now you'll need to patch OpenSplice with this diff:

```diff
--- C:\dev\opensplice\HDE\x86_64.win64\include\include\os_stdlib.h
+++ (clipboard)
@@ -66,7 +66,9 @@
 
 #define MAXHOSTNAMELEN MAX_HOSTNAME_LEN
 
+#if _MSC_VER < 1900
 OS_API extern int snprintf(char *s, size_t n, const char *format, ...);
+#endif
 
 OS_API extern char *optarg;
 OS_API extern int optind, opterr;
```

There's an already patched tarball here: https://github.com/osrf/opensplice/releases/download/6.4.0-0/opensplice-Win64VS2013-with-VS2015-patch.zip

### Installing a few dependencies

Next install `EmPy`:

```
> pip install empy
```

Next install `Nose`:

```
> pip install nose
```

Next install `PEP8`:

```
> pip install pep8
```

### Building the ROS 2 Code

In order to build the ROS 2 Code you must first "source" the `release.bat` file provided by OpenSplice:

```
> call C:\dev\opensplice\HDE\x86_64.win64\release.bat
```

Then simply run this command in the `\dev\ros2` folder:

```
> python src\ament\ament_tools\scripts\ament.py build
```

----

### Troubleshooting

NOTE (esteve): I had to install Visual C++ 2010 Express too (in addition to Visual Studio 2015) because Python 3.4.1 now requires Visual C++ 10.0 to compile extensions:

https://www.visualstudio.com/en-us/downloads#d-2010-express
http://stackoverflow.com/questions/28251314/error-microsoft-visual-c-10-0-is-required-unable-to-find-vcvarsall-bat

Follow up (wjwwood), you can also just install Trollius from `pip` before building since it will then get it as a Python wheel which doesn't require compiling, e.g. `pip install trollius`.