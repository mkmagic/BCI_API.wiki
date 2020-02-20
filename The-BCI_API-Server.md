# Creating a custom communication server for your experiment
In order to build an experiment that combines various measuring instruments and different software, communication paths between the components need to be set up and allow for fast and safe data transfer. In order to achieve that, you can use the custom Server API that will allow you to construct and manage communication paths between components with ease.

Credit for creating the server and contributing to this documentation goes to **Lotan Levy** and **Yoav Hayun** under the supervision of **Hadar Levi Aharoni** from the Hebrew University of Jerusalem.

## Table of contents
* [Requirements](#Requirements)
* [Starting up the server](#Starting-up-the-server)
* [Planning the flow of the experiment](#Planning-the-flow-of-the-experiment)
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
4. If you manage to run the server but you see some gibberish as in the image below and not the output and prompt as in the image above then install PyCharm and open the BCI_API project. Then navigate to the directory BCI_API\Server\ and run the file Server.py (using the options and not via the 'Terminal').
![](https://i.ibb.co/7C7YcfJ/Server-gibberish.png)

## Planning the flow of the experiment
First, you will need to figure out the components used in the experiment.
Components consist of measuring devices, software components that process or create
data, a game environment that interacts with the subject, etc.

You then must plan how the data should between the components, and define that flow in a
simple configuration file. The configuration file defines communication paths between the
components. One component **creates data**, and other components are **client of that data**.
You can imaging a communication path as a way for a component to broadcast data to
other components like a radio station.

![](https://i.ibb.co/D8TpFzb/communication-paths-server.png)

The server provides a simple, socket based, API for sending or receiving data. Using a
socket based API allows the server to work with a very wide range of components. In addition to that, the BCI_API repository includes files for easy integration with common programming languages used to construct psychophysical experiments - Python, Matlab, and Unity. More on that can be read on the pages regarding integration with [[Python|Integration with Python]], [[Matlab|Integration with Matlab]], and [[Unity|Integration with Unity]].

For example, let's imagine you wanted to construct an experiment that tests whether or not different shapes and colors
attract different attention from people. This experiment displays shapes of different colors
to a subject, while tracking the subject’s eye focus on the screen and his brain activity. Planning the flow between the different components in the experiment might look something like this - 

![](https://i.ibb.co/h7pHL01/colors-experiment.png)

After you have planned the flow of your experiment, you can use the [server's users interface](#The-user-interface) to define the various communication paths or, alternatively, you can create a [configuration file](#Creating-configuration-files-for-your-experiment) for your experiment with commands the server's UI recognizes and have the server execute all commands from the file, to reduce typing time and redundancy. We will explore both options.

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

## Creating configuration files for your experiment
The server's interface can execute commands directly from a file, this is what the `.read` command
does. This way you have the ability to write whatever recurring commands you need for the
experiment into a file to be executed whenever needed. In addition, This allows for the creation of a configuration file where each argument (i.e. component) is defined in a single line of code, which makes input validation and documentation uncomplicated.

To create a configuration file, simply type each command to be executed by the server on a separate line in a text file. You then must save the file with a **.config** extension at the end of it's name. When you want to execute the commands from the configuration file, feed the `.read` command the path of the configuration file and run the command, as shown here - 

![](https://i.ibb.co/LxR3B77/config.png)

Which will run the commands that appear in _CarGame.config_.