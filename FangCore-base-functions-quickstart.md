# Welcome to the Quickstart guide! This quickstart is for the FangCore base functions portion of Versions 1.0 and 1.1
## Creating a simple command-parsing integrated system, or just an operating system for short, can be made simple with FangCore.

## To start, simply import the fangcore library
```py
import fangcore
```
## There are two different class names for accessing the FangCore base. Either "fang" or "FangCore" can be used. Simply define an object under either class name.
```py
import fangcore

fang = fangcore.fang() #from 1.0, supported by 1.1
#or
fang = fangcore.FangCore() #from 1.1, not supported by 1.0
```
## FangCore will initialize all of its components. Let's add our first command. Creating a function-based command is really simple. Say we want our system to print "Hello back!" every time we type hello. This can be done by defining a base function, and binding it to a command using the `bind_command` method. 
```py
import fangcore

fang = fangcore.FangCore()

def HelloBack():
    print("Hello back!")

fang.bind_command("hello", HelloBack)
```
## When we run the script, nothing happens. This is because we have not fed FangCore a command to parse, so it cannot execute our provided command. To execute a command, we can use the `command` method, combined with Python's input method, you've got your first command prompt!
```py
import fangcore

fang = fangcore.FangCore()

def HelloBack():
    print("Hello back!")

fang.bind_command("hello", HelloBack)

fang.command(input("Enter a command: "))
```
## Our result will be:
```
Enter a command: hello
Hello back!
```
## if the command is not found, FangCore will return the parsed arguments, if the command is recognized, then it will return a False. To simplify, True if the command was not found, and False if it was. In short, this is useful for writing programs that have very large feature sets, but simply take up too much space with parsing and command logic involved.

