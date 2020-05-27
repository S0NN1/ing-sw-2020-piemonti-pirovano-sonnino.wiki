# Compiling

## Compiling sources

After installing and dowloading required software, clone this repo by either downloading the ```.zip``` and extract it, or using ``` git clone```.

Open a terminal, navigate to the folder and compile sources of the package by typing:
```
cd /path/to/folder
mvn clean package
``` 

A new folder called "target" will be created in the project home directory, inside it you will find the jar file, which already includes the project dependencies.

## Running the application

Once you met all the requirements, open a terminal and go to the project target directory (which has to be previously built with maven). Once there, execute these commands:

``` 
java -jar GC01-<version>-jar-with-dependencies.jar
```

You'll have to choose if you want to launch server, CLI client or GUI client by typing the option number on your keyboard.

In order to play, you'll have to launch at least one server and two clients (either CLI or GUI).

## Common problems
There are common problems that you could encounter while launching the jar, like:

* "java is not recognized as an internal or external command":

  java is not set in the enviromental variables, be sure to follow installation guide.

* "unable to access jarfile <file-name>":
    
   the entered file path is not correct or you didn't builf the project before running it.
