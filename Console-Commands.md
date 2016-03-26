#Console Commands

This documents the commands that can be entered into the console on the client.

## Server Commands

These commands are sent to the robot via the [Client Server Communication Protocol (CECIL)](https://github.com/QuickRecon/ScotchOARKit/wiki/Client-Server-Communication-Protocol-%28CECIL%29)

### Echo Command
The echo command prints the argument in the server log. It can be invoked with `echo` or `print` and takes one argument.
#### Example
Console: 
```
print hi
```
Client log: 
```
Command Sent E with args hi
```
Server log: 
```
Command Recieved:Ehi 
hi
```
### Game Controller
The Game Controller command is used to send gamepad data to the robot and the commands are formated in accordance with the documentation found at [Client Server Communication Protocol (CECIL)](https://github.com/QuickRecon/ScotchOARKit/wiki/Client-Server-Communication-Protocol-%28CECIL%29). It can be invoked with `gamecontroller` and takes one argument. 

#### Example
Console:
```
gamecontroller FFFFFF0000000000
```
Client log:
```
Command Sent G With args FFFFFF0000000000
```
Server log:
```
Command Received: GFFFFFF0000000000
FR: 100
FL: 0
BR: 100
BL: 0
```