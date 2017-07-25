Goal: To create a program capable of finding the best FRC targets from an image that are described in a file.  Multiple targets can be identified.

Input:
*     Camera Description File(s)
*     Focal Length
*     Distance From Ground (Camera Height)
*     Good color range to mask

Target Description File(s)
*     Height of target off of ground
*     Shape and size of shape

Robot Description File
*     Robot hostname

Output:
* Distance and angle to found targets sent to robot.

Stretch Goal:  Add communication between Jetson and RoboRIO.

User Story 1 (Member of Team 254):
* Clone public repo
* Make a target description file(s)
* Test target description file(s)
* Deploy to NVIDIA Jetson
* Add java communications class to java RoboRIO Project.

