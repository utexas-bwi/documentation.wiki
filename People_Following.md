Goal: Use the kinect, hokuyo, and segway base to create a people hunting machine.

People to Yell at
-----------------

-   Oliver Croomes
-   Ji Won Min

Plan
----

<h3>
General overview

</h3>
The segbot is already able to detect gestures and avoid obstacles. We will use the velocity assigning code Assignment 1 from CS378 this past spring to integrate our projects and have the robot chase after a person while avoiding objects. The robot will only begin the chase when the person gestures the “Kung Fu” pose and will stop once the robot gets close enough.

<b>Kung Fu pose:</b> [1](http://www.youtube.com/watch?v=E1YJ6zSWLVs) see 1:50.

<h3>
Timeline

</h3>
-   <b>Jun 11:</b> Create outline of project details and a timeline for subtasks.

-Update: Bender is the only segbot with openni_tracker which is needed for gesture recognition. However, Bender is the only robot without a laser scanner, which is needed for object avoidance.
\*<b>Jun 14:</b> Create messages for skeleton_listener to sent to asg1. Revise asg1 to listen to new messages rather than blob messages.
\*<b>Jun 24 - 28:</b> Continue with code integration.
-Update: Code compiles but the messages are not going through from skeleton_listener to asg1.
\*<b>July 1 - 5:</b> Messages are still not going through from skeleton_listener to asg1. Need assistance with ros message setup. All code is written. However, a new way of when to halt the robot should be implemented because of all the noise for openni_tracker.
\*<b>July 8 - 12:</b>

-   <b>July 15 - 19:</b>
-   <b>July 22 - 26:</b>
-   <b>July 29 - Aug 2nd:</b>
-   <b>Aug 5 - 9:</b>
-   <b>Aug 12 - 16:</b>
-   <b>Aug 19 - 23:</b>
-   <b>Aug 26 - 30:</b>
