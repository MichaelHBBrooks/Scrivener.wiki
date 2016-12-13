

# Development Installation Instructions
You don't need to follow this to the letter, but if you end up with a problem and you're deviating from the path, it's your own fault.

##Install Eclipse with C++
Go to [the official Eclipse website](https://eclipse.org/cdt/). Install it wherever you want.

##Install Mingw-w64
Go to [the official Mingw-w64 website](https://mingw-w64.org/doku.php/download) and download the appropriate build. If you want to take the shortcut, then go to the **Pre-built toolchains and packages** section and follow the link on the "Mingw-builds" row with GCC version 4.9.2.

When you go to install it, you can use these settings:

Version: 6.2.0

Architecture: x86_64

Threads: posix

Exception: seh

Build revision: 1

The default installation location should be:
C:\Program Files\mingw-w64\x86_64-6.2.0-posix-seh-rt_v5-rev1

##Set your environment variable
When a user signs on, he or she is told a generic list of places that can expect to run certain executables. The mingw-64 path needs to be added to this path list.

###Windows 7
Start Menu -> Control Panel -> System -> Advanced system settings -> Advanced tab -> Environment Variables... -> User variable for <user name>

If **path** does not exist, create it. Otherwise edit it. Multiple environment variables must be separated by semicolons.

Assuming the program location is the default as listed above, add the following path:

C:\Progra~1\mingw-w64\x86_64-6.2.0-posix-seh-rt_v5-rev1\mingw64\bin

##Check out the Git repository
There are a few useful guides out there already:
* [EGit/User Guide](http://www.vogella.com/tutorials/EclipseGit/article.html)
* [Lars Vogel - Git version control with Eclipse Tutorial](http://www.vogella.com/tutorials/EclipseGit/article.html)

##Configure Eclipse Project Settings
With the Git repository checked out and a local copy created in the form of a Project in Eclipse, Eclipse must be told how to handle the files.

Right click the project and go to properties.

C/C++ Build -> Tool Chain Editor

Current toolchain: MinGW GCC

C/C++ Build -> Settings -> GCC C++ Compiler -> Dialect

Language standard: ISO C++11

##Configuration Complete
If these instructions are incomplete, pester Michael Brooks to refine them.