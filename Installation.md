# Using the self-contained installer (recommended)
Download the correct installer based on your OS from releases page.
Once downloaded, open it and install the application following the steps provided.

(**WINDOWS ONLY**) In order to enable ANSI colors on command line interface (cmd) you must run the provided batch file with administrator rights before playing.

(**MACOS ONLY**) Due to a bug with jpackage after installation, you need to run the .sh instead of the default shortcut in Applications folder.

**WARNING:** For the best CLI experience, it's required a minimum resolution of 1920x1080 and a monospace font; based on the font size, DPI scaling and line spacing you might want to zoom out/in your terminal, or run it in fullscreen mode.
If these requirements are not met we cannot ensure a high quality CLI experience.
# Using JAR files
## System Requirements
- Linux, MacOS or Windows OS with an active terminal.
- Java SE JDK 14 ([OracleJDK](https://jdk.java.net/14/) or [OpenJDK](https://openjdk.java.net/projects/jdk/14/)).
- [Maven](https://maven.apache.org/) framework version 3.0 (or newer).

**WARNING:** For the best CLI experience, we suggest using a native linux terminal with a monospace font with size
set to 12 (or below), a line spacing set to 0.9 (or below) and a screen resolution of 1920x1080 (100% DPI).
The terminal should run in fullscreen mode or maximized window mode.
If these requirements are not met we cannot ensure a high quality CLI experience.

## Windows
Download [conEmu](https://conemu.github.io/) terminal.

If you use [Windows Subsystem for Linux (WSL)](https://docs.microsoft.com/en-us/windows/wsl/install-win10) or [MinGW](http://www.mingw.org/) you can skip to Linux installation steps.

Alternatively if you use Windows Command Line follow the steps below and run the provided ```.bat```.

### Installing Java

Download [Oracle Java 14](https://www.oracle.com/java/technologies/javase/jdk14-archive-downloads.html) or [OpenJDK 14](https://download.java.net/java/GA/jdk14.0.1/664493ef4a6946b186ff29eb326336a2/7/GPL/openjdk-14.0.1_windows-x64_bin.zip).

Extract content from the zip folder to your preferred location, then go to ```Start>Edit the system environment variables>Environment Variables ...``` 

In the User Section select ```Path``` variable and click on ```Edit```; select ```New``` and type ```C:\Users\<your-user>\<path-to-extracted-folder>\bin```, then save and exit.

Open ```Start>cmd.exe``` and verify your Java version by typing the following command:
```
java -version
```
### Installing Maven

Download [Maven](https://mirror.nohup.it/apache/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.zip).

Extract to preferred location and repeat above steps.

Verify your Maven version by typing the following command:
```
mvn --version
```
## Linux

If you want to download Maven and JavaJDK with your package manager be sure to fulfill the system requirements otherwise follow the next steps.

### Installing Java
Download JavaJDK based on your [distro](https://www.oracle.com/java/technologies/javase-jdk14-downloads.html) or OpenJDK 14 [here](https://download.java.net/java/GA/jdk14.0.1/664493ef4a6946b186ff29eb326336a2/7/GPL/openjdk-14.0.1_linux-x64_bin.tar.gz).

**Linux Platforms**

Navigate to your preferred install location and extract the .tar.gz archive file using:

```
tar zxvf jdk-14.<version-number>-x64_bin.tar.gz
```

Now let's set the ```PATH``` variable by typing the following code:

``` 
cd $HOME 
nano .bashrc
```

Add the following line to the end of ```.bashrc```:

``` 
export PATH=/<path-to-extracted-folder/bin:$PATH
```

Verify your Java version by typing the following command:

```
java -version
```

**Debian-Based Linux Platforms**

Type:

```sudo apt install /path/to/package/name.deb```

Verify your Java version by typing the following command:

```
java -version
```

**RPM-Based Linux Platforms**

Type the following command to install the package:

```
rpm -ivh jdk-14.<version-number>-x64_bin.rpm
```

Upgrade the package using the following command:

```
rpm -Uvh jdk-14.<version-number>-x64_bin.rpm 
```

You can now delete the ```.rpm``` file and verify your installation by typing: 

```
java -version
```

### Installing Maven

Download [Maven](https://mirror.nohup.it/apache/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz), extract it with:

```
tar zxvf maven.<version-number>-x64_bin.tar.gz
```

Set ```PATH``` variable by appending this command to ```.bashrc``` as previous steps:

```
cd $HOME 
nano .bashrc
export PATH=/<path-to-extracted-folder/bin:$PATH
```
## MacOS

### Installing Java

Download [JavaJDK 14](https://www.oracle.com/java/technologies/javase/jdk14-archive-downloads.html), double-click on ```.dmg``` file and **Install** it.

Verify your Java version by typing the following command:

```
java -version
```

### Installing Maven

Follow Linux installation steps.