# UNDER CONSTRUCTION

# Installing ROS 2 from source on OS X

## System requirements
We support OS X Yosemite (10.10.x)

## Install prerequisites
You need the following things installed to build ROS 2:

 * XCode *(needed to have a compiler; you probably already have this)* : Fire up the "App Store" application and search for "xcode".  It's a free (if very very large) download.  Install that.
 * Java Development Kit (JDK) *(currently required to compile the OpenSplice DDS implementation; that requirement will probably go away in the future)* :
  * Go to http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
  * Accept the license terms and download the "Mac OS X x64" version of the `.dmg` file.
  * Install from the `.dmg`.
  * **Optional** : in a terminal, check that you have a `jni.h` and that your version of `java` is 1.8:

            $ find /Library/Java | grep jni.h
            /Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home/include/jni.h
            $ java -version
            java version "1.8.0_60"
            Java(TM) SE Runtime Environment (build 1.8.0_60-b27)
            Java HotSpot(TM) 64-Bit Server VM (build 25.60-b23, mixed mode)
 * homebrew *(needed to install pretty much everything else that we'll use)* : follow instructions at http://brew.sh/

