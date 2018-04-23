## 按道理应该在CMakeLists.txt and package.xml 中同时添加actionlib and actionlib_msgs的依赖，如下所示：
**CMakeLists.txt**　<br>
`find_package(catkin REQUIRED genmsg actionlib_msgs actionlib)
 add_action_files(DIRECTORY action FILES DoDishes.action)
 generate_messages(DEPENDENCIES actionlib_msgs)`

**package.xml** <br>
`<build_depend>actionlib</build_depend>     
 <build_depend>actionlib_msgs</build_depend>     
 <run_depend>actionlib</run_depend>     
 <run_depend>actionlib_msgs</run_depend>`  
但会报错：
> CMake Error at /home/steven/Project/serverpad_vision/build/communicate_common/sp_msgs/cmake/sp_msgs-genmsg.cmake:68 (add_custom_target):
>   add_custom_target cannot create target "sp_msgs_generate_messages_cpp"
>   because **another target with the same name already exists**.  The existing
>   target is a custom target created in source directory
>   "/home/steven/Project/serverpad_vision/src/sp_track".  See documentation
>   for policy CMP0002 for more details.
> Call Stack (most recent call first):
>   /opt/ros/kinetic/share/genmsg/cmake/genmsg-extras.cmake:307 (include)
>   communicate_common/sp_msgs/CMakeLists.txt:46 (generate_messages)
**感觉可能意思是重复生成编译，目标已经存在**

## 解决
不在package.xml文件中添加任何上诉关于actionlib的东西，编译通过。

_**注**_：王鹏工程中生成actionlib的包的package.xml也没有写依赖actionlib的任何东西