# Info
We are using a fat jar system that has all libraries and natives included making it easier to run. This may cause some minor issues in some platforms (mostly Linux) that we are not full support on the client side but the server side is supported. If you want stable versions then download from the release page on GitHub 

#Server
##Auto run on startup
You **need** a SysVinit OS and OpenSSL. (Eg. Debian, Ubuntu, Arch, BSD Family, ect...)
Download the [Script](https://raw.githubusercontent.com/QuickRecon/ScotchOARKit/master/Scripts/Startup.sh) and rename it to what you want. Move the script to /ect/init.d/ and run:   
<!-- -->
    update-rc.d "script name" defaults
<!-- -->
This script will auto download the latest jar if required on Jenkins (MD5 Hash)
##Download and Run
Download the [jar](http://jenkins.zenoton.com/jenkins/job/ScotchOARKit/lastSuccessfulBuild/artifact/target/OARKit.jar/) and run java -jar "jar name" server  
#Client
Download the [jar](http://jenkins.zenoton.com/jenkins/job/ScotchOARKit/lastSuccessfulBuild/artifact/target/OARKit.jar/) and run java -jar "jar name". 
#Queries
If you have any problems please post the **full** log on an issue and if the client is on Linux please add the tag Linux. We do not full support the **client** on Linux