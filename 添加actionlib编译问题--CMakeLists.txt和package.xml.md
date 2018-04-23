按道理应该在CMakeLists.txt and package.xml 中同时添加actionlib and actionlib_msgs的依赖，如下所示：
**CMakeLists.txt**　<br>
`find_package(catkin REQUIRED genmsg actionlib_msgs actionlib)
 add_action_files(DIRECTORY action FILES DoDishes.action)
 generate_messages(DEPENDENCIES actionlib_msgs)`

**package.xml** <br>
`<build_depend>actionlib</build_depend> <br>
 <build_depend>actionlib_msgs</build_depend> <br>
 <run_depend>actionlib</run_depend> <br>
 <run_depend>actionlib_msgs</run_depend>` <br>