This tutorial shows how to set up the Segway robot, the PC, and run a navigation demo.

The Robot consists of:

1.  Segway base
2.  Car battery
3.  power inverter
4.  Kinect camera
5.  netbook

**Turning on the robot**

To turn on the robot, first flip the switch on the power inverter that rests on top of the car battery. The inverter powers the segway base and the kinect camera. After you flip the switch there will be a little LED on the inverter that flashes and stays a solid color, meaning it is on and working. Turning the segway base is a little tricky to turn on. There are two buttons, green and yellow, you must press to turn on the base. First press the green to power on the base, you'll feel it sink and stay sunken. Afterward you press the yellow button to turn on the processor, you'll hear an audible beep when it is on. Picture for reference: <http://pharos.ece.utexas.edu/wiki/images/thumb/0/01/Segway-rmp50-buttons.jpg/600px-Segway-rmp50-buttons.jpg> The tricky part is getting to the buttons because they are hidden behind the car battery with little space to fit your hands into. The breaks for the wheels are activated when you turn on the segway base so if you need the robot in a specific location have the power off and push the robot. After turning the segway base on, the only thing left is to turn on the netbook. Open it and press the power button and wait until it gets to a black screen with white text. The hard drive is encrypted and asks you to enter a password as the first screen. Press ESC and it will ask you to select the partition to load, press 2 and it should load into the Bootloader. Press ENTER to load Ubuntu, then wait for login screen. Log into “Lab” with password “longhorn” , then shut the netbook lid to conserve power. Now the robot is ready, powered, and no longer needs to be physically interacted with.

Note: structure subject to change.

**PC Setup and Demos**

Turn on the “Vision-1” PC in the lab and wait for the bootloader screen to show on screen. Theres a graphical error and the bootlooader screen doesn't show correctly but does open, you can tell by the purple/crimson color of the screen. You can either wait for Ubuntu to automatically load or hold the power button to do a hard reset and the bootloader screen will appear normally. If you did a hard reset choose the first ubuntu option on screen. During login screen use the same password, “longhorn”, to get into the Lab user on the PC. After the desktop loads, check the internet connections in the top-right part of the screen. There should be Connection 1 and Connection 2. The PC only uses the ethernet connection 2 so disabling connection 1 will help get rid of “no connection” windows that appear. After connection 1 is disabled there will be two arrows signifying that the PC is connected to the internet. If it does not, check the black ethernet cord to make sure it is connected to the PC and the port on the wall labeled 1535. Open an internet browser and try loading a webpage. It won't load a page, but after a refresh or two the page will redirect to cs.Horatio.net webpage. You will need to sign into the private network by clicking on “Log in” and entering your CS ID and password. The next page will say “Authorized” if you entered your password and id correctly or it will show an error page. After logging in you can access any webpage. Next you should open a terminal console and type the following code to SSH into the netbook.

` Vision $ ssh lab@128.83.158.21`

It will then ask you to input a password if you wrote the correct user and IP address. Password is same as before, “longhorn”. The console will show a welcome message and current directory should change from “Vision” to “Pharos”, these two names will help identify which terminal corresponds to the PC and the segway. Now that you have connected to the netbook, run the next command to have access to the internet through the netbook

` Pharos $ horatio.py`

No notable change will show if you have inputted your CS ID and password correctly, but an error will show if you did not input the correct information. Now you're ready to run some navigation programs.

Apart from the terminal connected to the Segway robot, open 2 more terminal windows. In the first one run enter the command “roscore” to open the rosmaster on the PC. You can minimize this window. In the Pharos terminal type the following command to launch the AMCL/SBPL autonomous navigation.

` Pharos $ roslaunch segbot_navigation amcl_sbpl_demo.launch`

You can use TAB to auto complete and save time when typing commands. There will be a lot of activity in this terminal but it will stop after saying “Sim Period: 2.0” and “changing topic: Scan”, this is when everything has been setup correctly.

In the second terminal you opened enter the following command to open RVIZ on the PC.

` Vision $ roslaunch segbot_navigation rviz.launch`

Another window will appear and will show the static map of the area and a model segbot with many actively moving white particles.

After rviz you've successfully setup the segway robot, PC, and ran a navigation program.

Note: The navigation program is running but the robot itself will not move unless given a pose estimate and goal location.

**Shutdown and Charging**

After you've finished working on the segbot robot its important to charge the netbook and car battery. Out of the two, you'll be working within the capacity of the netbook battery, around 4 hours, while the car battery can last for a good amount of time. To turn off the robot, press the green button located behind the car battery(pictured in the link above) once, then turn off the power inverter. The netbook charger is located on the wall to the right of the entrance to the robotics laboratory where the rolled up green surface is located. To charge the car battery, remove the current jumper cables on the batter, place the battery charger's jumper cables onto the battery. **Before connecting the charger to the wall make sure that the jumper cables are on the correct +/- poles**. Select the 3rd battery size option( 12V) on the charger and it will start to charge the battery.
