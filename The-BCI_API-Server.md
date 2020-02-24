# Creating a custom communication server for your experiment
In order to build an experiment that combines various measuring instruments and different software, communication paths between the components need to be set up and allow for fast and safe data transfer. In order to achieve that, you can use the custom Server API that will allow you to construct and manage communication paths between components with ease.

Credit for creating the server and contributing to this documentation goes to **Lotan Levy** and **Yoav Hayun** under the supervision of **Hadar Levi Aharoni** from the Hebrew University of Jerusalem.

## Table of contents
* [Requirements](#Requirements)
* [Starting up the server](#Starting-up-the-server)
* [The user interface](#The-user-interface)
* [Creating configuration files for your experiment](#Creating-configuration-files-for-your-experiment)

## Requirements
1. You'll need a version of Python 3 installed on your machine (the server was tested with 3.5, 3.6 and 3.7 but any version of Python 3 should be fine). Make sure it appears in the PATH system variable so that command prompt can access it.
If you install Python now, tick the 'Add to PATH' option:
![](https://i.ibb.co/HpH18XG/Python-install.png)

## Starting up the server
Start by cloning the **BCI_API** repository onto your machine. Then, using a terminal or command prompt, navigate to the path where you have cloned the repository into. Navigate to the folder named **Server** and then type **run** into the terminal and press enter. 
At this point there might be errors due to missing packages. In that case install them and then try to run the server again.

If all the required packages are installed the server will run and you will be presented with its API.

![](https://i.ibb.co/rpM8FvB/server-run.png)

### Troubleshooting
1. Make sure you navigated to the correct path! **BCI_API\Server**
2. Make sure you have a version of Python 3 installed on your machine and that it appears in the PATH system variable so that command prompt can access it.
3. If you get an error message regarding a missing package, use **pip install package_name** to install it.
4. If you manage to run the server but instead of being presented with the API shown above you see some gibberish being outputted to the screen, the terminal is having a problem presenting ANSI characters - 
![](https://i.ibb.co/7C7YcfJ/Server-gibberish.png)

**To solve the problem in the CMD terminal** you can install the **Ansicon** package that handles presentation of ANSI characters in the CMD terminal. 
1. [Download ansicon](http://adoxa.altervista.org/ansicon/) (Or alternatively, clone the [ansicon repository](https://github.com/adoxa/ansicon) directly).
2. Unzip the files to a permanent location. One such place could be inside BCI_API\Server - create a new folder called ansicon.
3. Open CMD and navigate to the path where you have unzipped the files. Depending on the type of your machine (32 bit or 64 bit), navigate to x86 or x64, respectively. 
```cmd
C:\BCI_API\Server> cd ansicon
C:\BCI_API\Server\ansicon> cd x64
```
4. Type `ansicon -i` to install.
```cmd
C:\BCI_API\Server\ansicon\x64> ansicon -i
```
5. You can now repeat the stages mentioned above in [Starting up the server](#Starting-up-the-server) and the server should run without displaying gibberish.


## The user interface
**The server operates on a command line based user interface.**

The interface provides the following output when the program starts:

![](https://i.ibb.co/rpM8FvB/server-run.png)

As you can see, the server presents you with instructions on how to exit the program, and some other useful
commands.

**Note: at any time you can add the flag `− h` to any command, to get documentation on the current
command being typed.** For example, When adding the flag to the ′server′ command, we get
the following output:

![](https://i.ibb.co/MCNjwFt/server-h.png)

Which states the usage of this command, all subcommands that can be used and their
description.

**Note: the server's user interface supports command auto completion!** You can press `TAB` at any
point to get suggestions for auto completion:

![](https://i.ibb.co/7WgjDGH/server-tab.png)

Whenever there is only a single valid suggestion, the keyword would be completed
automatically.

The auto completer also provides hints and is versatile in the types of completions it can
perform. For example:

![](https://i.ibb.co/Yh3XYBD/expecting-path.png)

**Add explanation on list of commands!**

## Creating communication paths 
At this point you need to create the communication paths between the server and the other components of your experiment (e.g. Matlab, Unity, Python) which may be running on the same computer as the server or another computer.




The server's interface can execute commands directly from a file, this is what the `.read` command
does. This way you have the ability to write whatever recurring commands you need for the
experiment into a file to be executed whenever needed. In addition, This allows for the creation of a configuration file where each argument (i.e. component) is defined in a single line of code, which makes input validation and documentation uncomplicated.

To create a configuration file, simply type each command to be executed by the server on a separate line in a text file. You then must save the file with a **.config** extension at the end of it's name. When you want to execute the commands from the configuration file, feed the `.read` command the path of the configuration file and run the command, as shown here - 

![](https://i.ibb.co/LxR3B77/config.png)

Which will run the commands that appear in _CarGame.config_.