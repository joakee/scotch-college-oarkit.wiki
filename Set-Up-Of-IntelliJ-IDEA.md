### Requirements

* Java 8
* Python **2.7**
* Python Plugin on IDEA (will prompt when cloning the repo)

***

### Cloning

## IDEA
1. Open IDEA and go to Clone from Version Control
2. Select GitHub and Sign in
3. From the drop down select this repo if you have already contributed to it or are watching/star

## Command Line - NOT RECOMMEND!
Make a new directory and go git clone https://github.com/QuickRecon/ScotchOARKit.git

***

### Start up of new project
1. IDEA will ask for auto import of Maven. Click auto import
2. It will ask you to install a python module and restart select yes
3. Whilst the python module is download go up to the top right and select project settings
4. Go to project and select Project SDK to be Java 8. You may need to click new and find your Java Home
5. Go to modules and go to OARKit and under sources delete Java\src\com in Source Folders
6. Restart IDEA (from downloading python module) and go back into Project Settings -> Modules
7. Python should have a python symbol now on it and click it and under dependencies select python executable (if needed go to new...)

***

### Set builds
1. At the top you should see a grayed out play button and next to it a down icon. Click down icon then edit configurations
2. In here click the add button -> Maven
3. In "command line" add clean generate-resources compile package
4. Name your maven build at the top
5. Click add -> Application
6. Set Working Directory to Java module
7. Set class path of module to Java
8. Set Main class via the three dots at the side then Main
9. Name your build
10. Do the same as before (5-9) but add program arguments as server

***

### Queries
Don't be afraid to post a issue up about the issue or if you know my email/name then send me something or see me during the day