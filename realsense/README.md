curl -LO https://github.com/realsenseai/realsense-ros/archive/refs/heads/ros2-master.zip
unzip ros2-master.zip realsense-ros-ros2-master/realsense2_description/meshes/*
unzip ros2-master.zip realsense-ros-ros2-master/realsense2_description/urdf/*
xacrodoc realsense-ros-ros2-master/realsense2_description/urdf/test_d435_camera.urdf.xacro -p 'realsense2_description:=realsense-ros-ros2-master/realsense2_description/' > d435.urdf
ry-import-urdf d435.urdf -no-color

