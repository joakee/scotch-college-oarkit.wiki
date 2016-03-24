# Overview
The CECIL (**C**lient s**E**rver **C**ommun**I**cation protoco**L**) is responsible for carrying game controller state information from the client to the server, where it is interpreted.  There are four main classes of command, each designated by a different preceding flag: game controller (G), manual command (M), system command (X), and other (No Flag).

## Game Controller
After its preceding flag, a game controller command is made up of two parts, a string of six hexadecimal digits and a string of twelve 0s and 1s.  The hexadecimal digits are used to indicate the positions of each axis on the game controller and the 0s and 1s are used to send button positions.

### Gamepad Axis
This section consists of 6 hexadecimal digits, each representing one of the gamepad axes.  Axis values are mapped as follows: -100% (down/left) - +100% (up/right) is mapped to 0 (down/left) - 7 (up/right).  The axes are communicated as follows:  

1 - LeftX  
2 - LeftY  
3 - RightX  
4 - RightY  
5 - HatX  
6 - HatY  

### Buttons
0 = False = Button up  
1 = True = Button pressed  

The values are stored as follows:  
1 - Square  
2 - X  
3 - Circle  
4 - Triangle  
5 - L1  
6 - R1  
7 - L2  
8 - R2  
9 - Select  
10 - Start  
11 - LeftClick  
12 - RightClick  
13 - (Home) - Excluded from protocol  

## Manual Command
Manual commands are used to provide manual control of what would normally be handled automatically.  This includes manual servo control, emergency shutdowns, and other specialty commands.

## System Command
System commands are used to control the server.  These commands will facilitate restarts of the server as well as manual intervention when handling errors.

## Other
Commands classified as 'other' do not have a special flag.  These are special commands used to initiate import actions such as stopping the server.  Below is a list of existing commands:

STOPSERVER - Stops the server, does not restart  
E-STOP - Initiates an emergency stop of all servos.  This is provides a redundant command to the manual emergency shutdown command.