First, make you have the lwr workspace loaded (```echo `source ~/lwr_ws/devel/setup.bash` >> ~/.bashrc``` and ```source ~/.bashrc```).

### Orocos basics

Documentation about the Orocos RealTime Toolkit (RTT) can found here :
http://www.orocos.org/stable/documentation/rtt/v2.x/doc-xml/orocos-components-manual.html

> The [orocos] Toolchain allows setup, distribution and the building of real-time software components. It is sometimes refered to as 'middleware' because it sits between the application and the Operating System. It takes care of the real-time communication and execution of software components.

All components are 'deployed' using a single executable called the 'deployer'. The main deployer has the ability to load component, connect them to exchange data, start, stop, change their rate etc. To launch it just type in a terminal :

```bash
deployer
```

[[media/deployer.png]]

Example of a simple 2 components deployement :
```ruby
# Let's load a built-in orocos component
loadComponent("hello","OCL::HelloWorld") # calls the constructor
# If you want to see its ports, properties, attribues :
ls hello
# You can see :
# Data Flow Ports:
# Out(U)      string the_results    =>
#  In(U)      string the_buffer_port <= ( use 'the_buffer_port.read(sample)' to read a sample from this port)
# It means it has 1 input port and 1 output port
#
# We'll build another component of the same type
loadComponent("hello2","OCL::HelloWorld")

# Let's connect their interface
# It's a bi-laterial connection that allow hello1 to connect with hello2's ports, attributes etc, and also hello2 to get data from hello
connectPeers("hello","hello2")

# Connect ports
connect("hello.the_buffer_port","hello2.the_results",ConnPolicy())
# The last argument ConnPolicy() is a structure that contains the way to send data
# from one component to another. Default is "DATA"

# Let's run everything

# Setting the activity of
# "hello"
# to a period of 0.1 seconds (10Hz)
# with the thread priority of 10 (0..99)
# It's a standard linux thread
setActivity("hello",0.1,10,ORO_SCHED_OTHER)

setActivity("hello2",0.2,25,ORO_SCHED_OTHER)

hello.configure() # calls configureHook() - registered as an 'operation' called 'configure'
hello.start() # calls updateHook()

hello2.configure()
hello2.start()

# Note that parenthesis are not required for void arguments

# Let's see the data :

hello.the_buffer_port.last
# It will show
# "Hello World !"
```

> Note : You can generate a simple test project with orocreate-catkin-pkg, but please prefer lwr_create_pkg

For further documentation, please refer to the official documentation.

### Orocos - ROS bridge

All the magic is done by [rtt_ros_integration](https://github.com/orocos/rtt_ros_integration).

Features you can expect :
* Transform the deployer into a ROS node (rtt_rosnode)
* Connect an Orocos port to a ROS topic (rtt_roscomm)
* Connect an Orocos operation to a ROS service (rtt_roscomm)
* Map Orocos Parameters with the ROS parameter server (rtt_rosparam)
* Get the  clock from ros (rtt_rosclock)
