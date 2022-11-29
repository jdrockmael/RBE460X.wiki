# Launching experiment

   '''
   roslaunch waffle_turtle_bot joycon.launch isExperiment:=1 case:=0 
   '''
## isExperiment
   0= run robot on the test map without math queastions

   1= run robot in the experiment map with math queastions

## case
   0= for debugging robot is driven using keyboard

   1= drive the robot with joysticks, basic visual display

   2= drive the robot with joysticks, basic visual display, with rumble

   3= drive the robot with joysticks, sensor visual display

   4= drive the robot with joysticks, sensor visual display, with rumble