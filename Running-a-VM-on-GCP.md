I'm running through setting up a GCP instance with ROS and Gazebo configured.
Gazebo is fairly hungry during simulations, so it's best to have a GPU available.
Unfortunately, I'm going to be away from my desktop for some time, so I'll need to configure one in the cloud for my purposes.

I create a new n1-standard-(4|8) instance with an nvidia-t4 on ubuntu 20.04.

TODO:

- figure out how to solve issues with the nvidia driver not being used by glmark2/gazebo
- write up more instructions for how to configure a VM from scratch on this project
- maybe build a packer image? ansible scripts? there should be in general an easy set of steps to get up and running, with a series of debugging steps to ensure that the environment works correctly.


- https://github.com/VirtualGL/virtualgl/issues/108
- https://virtualgl.org/Documentation/HeadlessNV