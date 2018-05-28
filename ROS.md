This is a quick guide to working with **`ROS`** (in the scope of this project). For more details,
["A Gentle Introduction to ROS"](https://www.cse.sc.edu/~jokane/agitr/) is a great guide. However, 
for the most detailed and expansive information check out the [official ROS wiki](http://wiki.ros.org/).


### What is ROS?
**`ROS := Robot OS`** is an open-source, meta-operating system for robots. It provides many features; however,
we primarily use it for modularity, message-passing between simultaneous processes, and handy robot packages.  

This is achieved by having multiple decoupled tasks running simultaneously (so-called **Nodes**). These **Nodes**
can communicate by posting **Messages** to **Topics** (using the _publisher/subscriber_ model).


### ROS Nodes
ROS Nodes can be written in either **`C++`** or **`Python`**. Nodes must be defined in the module directory
(more on this later). This following section will focus on the **`C++`** implementation.  


#### ROS Nodes (C++): Basics
At the top of your file, **`#include <ros/ros.h>`**. This includes the **`roscpp`** library which provides all
functionality required for publishing, subscribing, logging and many other relevant tasks.  
Each node needs to have the following initialization code in its **`main`** method:

```
ros::init(argc, argv, "mp_heuristic");
ros::NodeHandle nh;
```

First, **`ros::init()`** is pretty straight forward. It starts all the necessary ROS Code, and
declares the name of our node.  
Then, **`ros::NodeHandle nh`** initializes a new **`NodeHandle`**. This Handle is what we use to
access topics (publish/subscribe).


#### ROS Nodes (C++): Publish
In order to publish to a channel in ROS, you need to create a Publisher. This is done through
the **`NodeHandle`** we obtained earlier. For example:

```
ros::Publisher pub = nh.advertise<vape::Image>("/robocar/images/", 1000);
```

The **`advertise`** method depends on 2 parameters and a template. First, the template
(in this case **`vape::Image`**) specifies the message type of this topic. More on messages later.  
Second, the parameters are **`topic_name`** and **`queue_size`.** While **`topic_name`** is pretty
self-explanatory, **`queue_size`** can be a little trickier.  
**`queue_size`** defines the size of the queue where messages are stored (since topics work async).
This value should be large enough to prevent messages being lost, but not too large
(we can run into memory issues).  
`IMPORTANT:` If you set **`queue_size`** to 0, ROS will make the topic synchronous.
Be very careful about using this.


#### ROS Nodes (C++): Subscribe
To subscribe to a ROS topic, we register a **`ros::Subscriber`** with the **`NodeHandle`**.

```
void infer(const vape::Controls& cnt) {
    ...
}

int main(int argc, char** argv) {
    ...

    ros::Subscriber sub = nh.subscribe("/robocar/paths/", 1000, &infer);

    ros::spin();
}
```

The **`subscribe`** method requires 3 parameters. **`topic_name`** and **`queue_size`** are the
same as in **`advertise`**. However, **`subscribe`** doesn't require a template. Instead, you pass
a callback function with 1 parameter matching the message type of the topic.  

Finally, in the **`main`** method you add **`ros::spin()`**.  
This starts listening for messages on an infinite loop (until the Node is closed).  
Alternatively, you can use **`ros::spinOnce()`** if you only want to listen once.


### ROS Messages

**to be continued**
