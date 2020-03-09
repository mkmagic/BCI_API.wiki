## Introduction
The Server's remote control is a Graphical User Interface that allows you to monitor server activity in real time and send data through specific communication paths with ease. 

## Requirements
1. Python 3.5 - 3.6 - 3.7
2. Kivy - install it with ```pip install kivy```
3. If you get an error regarding **sdl2 missing**, you should install some kivy dependencies - 
```pip install docutils pygments pypiwin32 kivy.deps.sdl2 kivy.deps.glew --extra-index-url https://kivy.org/downloads/packages/simple/```
4. Before you can run the server remote control and access the server, you first must open the **backdoor** option from the server. [[Click here|List-of-supported-server-commands#The-backdoor-command]] to learn how to do that.

## Running the Server Remote Control GUI
To watch the explanatory video regarding using the GUI [click here.](https://youtu.be/4f2BV7HEhd8)

You can start up the GUI in a couple of ways -   
1. Navigate to BCI_API\Server in cmd and then type in the command **GUI**.
2. Navigate to BCI_API\Server and run the python file GUI.py
3. If you want to start both the server and the GUI, navigate to BCI_API\Server in cmd and type **run -gui** to start both of them.

You can then connect to the server by inserting the server's hostname (IP address) and the backdoor port number that you have set up. 