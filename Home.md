# Installing ROS Indigo

See http://wiki.ros.org/indigo/Installation/Ubuntu

# Setting up catkin workspace

See http://wiki.ros.org/catkin/Tutorials/create_a_workspace
# Creating a repository 

The first thing we need to do is create a repository in bitbucket

1. Go to https://bitbucket.org/ and register
2. Create a repository named rws2015_<your name>
3. Clone the repository in a folder in your catkin_ws/src

# Creating a player ros package inside the repository

    cd rws2015_<your name>
    catkin_create_pkg player_<your name> roscpp rospy

# Adding the source code of the node
Copy the subscriber tutorial from http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29

And implement a subscriber node.

#Changing the CMakeLists.txt

    cmake_minimum_required(VERSION 2.8.3)
    project(catkin_workspace)
    include(/opt/ros/indigo/share/catkin/cmake/toplevel.cmake)


#psilva 

    https://bitbucket.org/pgs21/rws2015_psilva
    hg clone https://mikemriem@bitbucket.org/pgs21/rws2015_psilva
    OK

