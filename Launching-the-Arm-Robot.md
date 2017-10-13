1. Every time you start working with the robot, you should disconnect it from charging. Find the charging connector from the battery charger and disconnect it. Please detach by holding the connectors only, and don't pull the connection apart using the wires as they may break off. 
2. Start the laptop and login
3. Turn on the arm and home it by pressing the yellow button
4. Turn on the base pushing the green button first and then the yellow button
5. Open a new terminal and run:  
   
````
roslaunch segbot_arm_launch segbot_v2.arm.launch use_xtion:=true
````

6. Check in a separate terminal if the xtion topics are running: 

````
rostopic list | grep "xtion"
````

7. Look in rviz to insure that no errors have occurred and localize the robot
8. Check if the arm is back drive able by pushing it. If it is stiff, then it has not been properly initialized.