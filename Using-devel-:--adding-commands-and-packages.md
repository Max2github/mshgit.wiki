# Makefile

## To add a package
Download the [packages repo](https://github.com/Max2github/msh-packages/) code (or just the package you want). If the packages repo is next to the mshgit repo code on your desktop (the folders are in the same parent folder):

    packages/
    mshgit/

Then you don't have to change anything. Should that not be the case, you'll may have to change the includes in the files of the packages. The correct includes should already be commented above or below the activ includes.

Now got to the mshgit folder:

    cd mshgit

and type

    make command action=package data=<your path to the package folder>

In most cases you'll want:

    make command action=package data=../packages/std-essential

Do not set the slash ("/") at the end!

## To add a single command
This is similar to adding a package.   
Copy your .c file to 

    mshgit/src/Commands/main

or 

    mshgit/src/Commands/sub

depending on what type your command is.  
Got to the mshgit folder and type the following command:

    make command action=add data=msh_command_<type>_<name of your command>

Finished :).

# Visual Studio
Build the devel project, set the commandline arguments in in the project properties under `Debug` and run it.