# Welcome to the Quickstart guide! This quickstart is for the FangCore portion of Versions 1.0 and 1.1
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
