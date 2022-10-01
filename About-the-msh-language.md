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
    >> 4
