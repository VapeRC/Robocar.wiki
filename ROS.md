This is a quick guide to working with **`ROS`** (in the scope of this project). For more details,
["A Gentle Introduction to ROS"](https://www.cse.edu/~jokane/agitr/) is a great guide. However, for the most detailed
and expansive information check out the [official ROS wiki](http://wiki.ros.org/).

### What is ROS?
**`ROS := Robot OS`** is an open-source, meta-operating system for robots. It provides many features; however,
we primarily use it for modularity, message-passing between simultaneous processes, and handy robot packages.  

This is achieved by having multiple decoupled tasks running simultaneously (so-called **Nodes**). These **Nodes**
can communicate by posting **Messages** to **Topics** (using the _publisher/subscriber_ model).

### ROS Nodes
ROS Nodes can be written in either **`C++`** or **`Python`**. Nodes must be defined in the module directory
(more on this later). This following section will focus on the **`C++`** implementation.  

##### ROS Nodes (C++): Include
At the top of your file, **`#include <ros/ros.h>`**. This includes the **`roscpp`** library which provides all
functionality required for publishing, subscribing, logging and many other relevant tasks.

##### ROS Nodes (C++): Publish

##### ROS Nodes (C++): Subscribe


**to be continued**
