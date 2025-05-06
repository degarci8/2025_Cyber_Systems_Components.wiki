The first phase of the project focused on establishing a foundation in which the hardware would function correctly. Without this basis, there would be no chance for the authentication system to function. 

The Raspberry Pi 4 was configured to work with these devices:
* Raspberry Pi Camera Module
* 4x4 Matrix Keypad
* Micro servo motor

Here we have the some of the configuration code to set up the Keypad:

` KEYPAD = [
    ['1','2','3','A'],
    ['4','5','6','B'],
    ['7','8','9','C'],
    ['*','0','#','D']
] `

` GPIO pin setup
ROW_PINS = [17, 27, 22, 5]    # R1, R2, R3, R4
COL_PINS = [23, 24, 25, 16]   # C1, C2, C3, C4 `

User Story: 
As a developer, I want to connect and test all hardware components so that the Raspberry Pi can physically support secure access control.

Proper GPIO assignments were documented & tested to ensure continuous communication between the Pi and each component. Photos were taken to showcase the hardware assembly and assist with troubleshooting, as we had to put it together multiple times over the past months.

This milestone helped to ensure that all of the core input and output devices were correctly connected and operational, that being said, we still need to download all dependencies to allow integration.