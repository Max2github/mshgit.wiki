# Welcome to the msh wiki!
## About the msh language:
msh can have many commands. However since the commit from [27 August 2022 8b8bc775071da8f0244849c99113a8ba0cda9e63](https://github.com/Max2github/mshgit/commit/8b8bc775071da8f0244849c99113a8ba0cda9e63), the commands are not in the sourcecode by default, but must be added manually before compiling.  
Commands and variables are always called by their name + "()" at the end. Variables can be set with the def command, or equals sign ("=").  
Here some examples:

This will display ">> Hello World!". The def command saves whatever is on the right side of the colum (":"), be it code, or just some values.

    def() hi : display() Hello_World!
    hi()

This will also display ">> Hello World!". The equals sign ("=") executes the code on the right side first, and the remaining value is assigned to the name on the left side.

    hi = Hello_World!
    display() hi()

In msh underscore ("_") signifies a space. If it is desired to print underscore or equals, use "&/underscore//" and "&/equals//" instead.  
Furthermore is the display command NOT in the sourcecode, be sure to add the [std-essential package](https://github.com/Max2github/msh-packages/tree/master/std-essential) before!

In msh there are also funcs with local variables and parameters. The call and print command are not in msh per default either, but they are both in the std-essential package :).   
Example:

    func() message(msg)
        print() new_message:_msg()\n
        4
    funcEnd()
    
    x = call() message(Hello_World!)
    display() x()

result:

    new message: Hello World
    >> x()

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