# ROS1-noetic-for-Ubuntu22

This repository was built follow steps in:https://www.reddit.com/r/ROS/comments/158icpy/compiling_ros1_noetic_from_source_on_ubuntu_2204

All code included, so you can skip "Create directory and download source", also in case of you can not download code normally from ROS server

## install instructor

(not verified,refer to the link if something wrong)

After clone this code,you may need to get necessary dependency first

```
sudo apt-get install python3-rosdep python3-rosinstall-generator python3-vcstools python3-vcstool build-essential
sudo rosdep init && rosdep update
```

skip hddtemp which is not exist in jammy

```
rosdep install --from-paths ./src --ignore-packages-from-source --rosdistro noetic -y --skip-keys hddtemp
```

compile and get the install_isolated folder

```
./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release
```

you can source in the install_isolated to activate ros1

```
source ./install_isolated/setup.bash
```

recommand to copy built file to usual /opt/ros so it can be used in usual way

```
sudo cp -r ./install_isolated /opt/ros/noetic
```

Tips:
1. Make sure you env is clean when building ROS1. Do not mass it up with ROS2, or you may met with trouble when building your projects. If you did, clean up compiled files and rebuild ROS1.
2. If you have a available catkin tool and be sure that all dependncy is installed, you can just catkin_make_isolated. It will be helpful if you need to rebuild ros1 from source code. In that case, delete all folder other than src, then catkin_make_isolated is all you need to do.
