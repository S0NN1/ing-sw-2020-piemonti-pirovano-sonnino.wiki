# Installation
## System Requirements
- Linux, MacOS or Windows OS with an active terminal.
- Java SE JDK 14 ([OracleJDK](https://jdk.java.net/14/) or [OpenJDK](https://openjdk.java.net/projects/jdk/14/)).
- [Maven](https://maven.apache.org/) framework version 3.0 (or newer).

**WARNING:** For the best CLI experience, we suggest using a native linux terminal with a font size
set to 12 (or below), a line spacing set to 0.9 (or below) and a screen resolution of 1920x1080.
The terminal should run in fullscreen mode or maximized window mode.
If these requirements are not met we cannot ensure a high quality CLI experience.

## Windows
Download [conEmu](https://conemu.github.io/) terminal.

If you use [Windows Subsytem for Linux (WSL)](https://docs.microsoft.com/en-us/windows/wsl/install-win10) or [MinGW](http://www.mingw.org/) you can skip to Linux installation steps.


Download [Oracle Java 14](https://www.oracle.com/java/technologies/javase/jdk14-archive-downloads.html) or [OpenJDK 14](https://download.java.net/java/GA/jdk14.0.1/664493ef4a6946b186ff29eb326336a2/7/GPL/openjdk-14.0.1_windows-x64_bin.zip).

Extract content from the zip folder to your preferred location, then go to ```Start>Edit the system environment variables>Environment Variables ...``` 

In the User Section select ```Path``` variable and click on ```Edit```; select ```New``` and type ```C:\Users\<your-user>\<path-to-extracted-folder>\bin```, then save and exit.

Open ```Start>cmd.exe``` and verify your Java version by typing the folowing command:
```java --version```
## Linux
## MacOS