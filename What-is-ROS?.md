## What is ROS?

ROS is an open-source, meta-operating system for your robot. It provides the services you would expect from an operating system, including hardware abstraction, low-level device control, implementation of commonly-used functionality, message-passing between processes, and package management. It also provides tools and libraries for obtaining, building, writing, and running code across multiple computers. ROS is similar in some respects to 'robot frameworks,' such as [Player](http://playerstage.sf.net/), [YARP](http://eris.liralab.it/yarp/), [Orocos](http://www.orocos.org/), [CARMEN](http://carmen.sourceforge.net/), [Orca](http://orca-robotics.sourceforge.net/), [MOOS](http://www.robots.ox.ac.uk/~pnewman/TheMOOS/index.html), and [Microsoft Robotics Studio](http://msdn.microsoft.com/en-us/robotics/default.aspx).

The ROS runtime "graph" is a peer-to-peer network of processes (potentially distributed across machines) that are loosely coupled using the ROS communication infrastructure. ROS implements several different styles of communication, including synchronous RPC-style communication over [services](http://wiki.ros.org/Services), asynchronous streaming of data over [topics](http://wiki.ros.org/Topics), and storage of data on a [Parameter Server](http://wiki.ros.org/Parameter Server). These are explained in greater detail in our [Conceptual Overview](http://wiki.ros.org/ROS/Concepts).

ROS is not a realtime framework, though it is possible to integrate ROS with realtime code. The Willow Garage PR2 robot uses a system called [pr2_etherCAT](http://wiki.ros.org/pr2_etherCAT), which transports ROS messages in and out of a realtime process. ROS also has [seamless integration with the Orocos Real-time Toolkit](http://www.willowgarage.com/blog/2009/06/10/orocos-rtt-and-ros-integrated).



### Operating Systems:

ROS currently only runs on Unix-based platforms. Software for ROS is primarily tested on Ubuntu and Mac OS X systems, though the ROS community has been contributing support for Fedora, Gentoo, Arch Linux and other Linux platforms.

While a port to Microsoft Windows for ROS is possible, it has not yet been fully explored.



### Releases:

The core ROS system, along with useful tools and libraries are regularly released as a [ROS Distribution](http://wiki.ros.org/Distributions). This distribution is similar to a Linux distribution and provides a set of compatible software for others to use and build upon.



### What is a Distribution?

A ROS distribution is a versioned set of ROS packages. These are akin to Linux distributions (e.g. Ubuntu). The purpose of the ROS distributions is to let developers work against a relatively stable codebase until they are ready to roll everything forward. Therefore once a distribution is released, we try to limit changes to bug fixes and non-breaking improvements for the core packages (every thing under `ros-desktop-full`). And generally that applies to the whole community, but for "higher" level packages, the rules are less strict, and so it falls to the maintainers of a given package to avoid breaking changes.



## List of Distributions

`Updated on May 2020.`

| **Distro**                                         |  **Release date**   |                          **Poster**                          |       **EOL date**       |
| -------------------------------------------------- | :-----------------: | :----------------------------------------------------------: | :----------------------: |
| [ROS Noetic Ninjemys](http://wiki.ros.org/noetic)  |      May 23rd,      | <img src="https://raw.githubusercontent.com/ros-infrastructure/artwork/master/distributions/noetic.png" alt="Noetic Ninjemys" width="200"/> |  May, 2025 (Focal EOL)   |
| [ROS Melodic Morenia](http://wiki.ros.org/melodic) |   May 23rd, 2018    | <img src="https://raw.githubusercontent.com/ros-infrastructure/artwork/master/distributions/melodic_with_bg.png" alt="Melodic Morenia" width="200"/> |  May, 2023 (Bionic EOL)  |
| [ROS Lunar Loggerhead](http://wiki.ros.org/lunar)  |   May 23rd, 2017    | <img src="https://raw.githubusercontent.com/ros-infrastructure/artwork/master/distributions/lunar_with_bg.png" alt="Lunar Loggerhead" width="200"/> |        May, 2019         |
| [ROS Kinetic Kame](http://wiki.ros.org/kinetic)    |   May 23rd, 2016    | <img src="https://raw.githubusercontent.com/ros-infrastructure/artwork/master/distributions/kinetic.png" alt="Kinetic Kame" width="200"/> | April, 2021 (Xenial EOL) |
| [ROS Jade Turtle](http://wiki.ros.org/jade)        |   May 23rd, 2015    | <img src="http://i.imgur.com/99oTyT5.png" alt="Jade Turtle" width="200"/> |        May, 2017         |
| [ROS Indigo Igloo](http://wiki.ros.org/indigo)     |   July 22nd, 2014   | <img src="http://i.imgur.com/YBCUixi.png" alt="I-turtle" width="200"/> | April, 2019 (Trusty EOL) |
| [ROS Hydro Medusa](http://wiki.ros.org/hydro)      | September 4th, 2013 | <img src="http://i.imgur.com/xvfZPAo.png" alt="H-turtle" width="200"/> |        May, 2015         |
| [ROS Groovy Galapagos](http://wiki.ros.org/groovy) |  December 31, 2012  | <img src="http://www.ros.org/images/groovygalapagos-320w.jpg" alt="G-turtle" width="200"/> |        July, 2014        |
| [ROS Fuerte Turtle](http://wiki.ros.org/fuerte)    |   April 23, 2012    | <img src="http://www.ros.org/images/fuerte-320w.jpg" alt="F-turtle" width="200"/> |            --            |
| [ROS Electric Emys](http://wiki.ros.org/electric)  |   August 30, 2011   | <img src="http://www.ros.org/news/resources/2011/electric_640w.png" alt="E-turtle" width="200"/> |            --            |
| [ROS Diamondback](http://wiki.ros.org/diamondback) |    March 2, 2011    | <img src="http://ros.org/images/wiki/diamondback_posterLo-240w.jpg" alt="D-turtle" width="200"/> |            --            |
| [ROS C Turtle](http://wiki.ros.org/cturtle)        |   August 2, 2010    | <img src="http://ros.org/images/wiki/cturtle.jpg" alt="C-turtle" width="200"/> |            --            |
| [ROS Box Turtle](http://wiki.ros.org/boxturtle)    |    March 2, 2010    | <img src="http://ros.org/wiki/boxturtle?action=AttachFile&do=get&target=Box_Turtle.320.png" alt="B-turtle" width="200"/> |            --            |



## Which distribution to use?

A rather arbitrary list of usecase driven recommendations. `Updated on May 2020.`

| New Capability             | Major Update Frequency | Recommended distro                                    |
| -------------------------- | ---------------------- | ----------------------------------------------------- |
| Preferred but not required | Not preferred          | Previous LTS ([Melodic](http://wiki.ros.org/melodic)) |
| Much preferred             | Acceptable             | Latest ([Noetic](http://wiki.ros.org/noetic))         |
| Much preferred             | Not preferred          | Switch to the latest LTS every 2 year                 |



| Platform                                             | Recommended distro                                           |
| ---------------------------------------------------- | ------------------------------------------------------------ |
| Specific platform is required                        | [See REP-3](http://www.ros.org/reps/rep-0003.html) for supported platform |
| Newer Gazebo is needed                               | Use [Noetic](http://wiki.ros.org/noetic) for Gazebo 11       |
| I want to use [OpenCV3](http://wiki.ros.org/opencv3) | [Kinetic](http://wiki.ros.org/kinetic), [Melodic](http://wiki.ros.org/melodic) or [Noetic](http://wiki.ros.org/noetic) |
| I want to use [OpenCV4](http://wiki.ros.org/opencv4) | [Noetic](http://wiki.ros.org/noetic)                         |