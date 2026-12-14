Assignment 4  for design of mechatronics systems

Name: Stuti Gaurav Mathur

ID: 9688

the file is uploaded as a zip file and needs to be downloaded to access

1- in terminal type:

      source ~/ros2_ws/install/setup.bash
      ros2 interface show face_msgs/msg/BBox
  #Shows the fields of the custom Box messages
2- in a separate terminal (while leaving the previous one running) type:

      source ~/ros2_ws/install/setup.bash
      ros2 run face_detector detector
  # publishes the boxes and the annotated image
3- in a separate terminal (while leaving the previous one running) type:
      
      source ~/ros2_ws/install/setup.bash
      ros2 run rqt_image_view rqt_image_view /image_with_detection
  # Opens a viewer showing the video with boxes around faces
4- in a separate terminal (while leaving the previous one running) type:

      cp ~/Downloads/vid.mp4 ~/ros2_ws/face.mp4
      source ~/ros2_ws/install/setup.bash
      ros2 run face_detector image_publisher --ros-args -p video_path:=$HOME/ros2_ws/face.mp4
  #Opens the video in  rqt_image_view and publishes it's frames
5- in a separate terminal (while leaving the previous one running) type:

      source ~/ros2_ws/install/setup.bash
      ros2 topic echo /raw_detection
#Printes the box sizes in real time as the video is played thus detecting the face's distance from the camera
      
