Before we delve into the various commands the server supports, remember that whenever a command's function is unknown to you, adding the `-h` flag after typing the name of the command will present the explanation of the command and the parameters you must give the command when running it.

Another important note is that as a rule of thumb, I recommend you strive to construct your experiments such that not much (and preferably nothing at all) needs to change in the structure  of communications between each run of the experiment. That way you can write a `.config` file that contains a list of commands and feed it into the server without needing to type in commands manually. Constructing the flow and structure of your experiment is covered in [[this section of the wiki. |Planning a new experiment]]

```
Server v1.0.0.0: A Communication Server
        To exit, enter one of the following ['exit', 'q', 'quit']
        to read commands from a file, enter one of the following ['.read', '.r']

        Tip: At any time, add '-h' flag to the command for help.


Server>
```

# Table of contents - Server Commands
* [The `component` command](#The-component-command)
* [The `.set` command](#The-set-command)
* [The `server` command](#The-server-command)
* [The `backdoor` command](#The-backdoor-command)
* [The `.read` command](#The-read-command)

# The component command
To watch the explanatory video regarding this command [click here.](https://www.youtube.com/watch?v=05Wd5gF1F4U&list=PL9ih8XZGUM230L2IFWkTJxE5AI1E1fyD8&index=4)

The component command is the sole command that you will use to define the structure and flow of the different communication paths for your experiment, and is therefore a command that you are likely to use a lot. Recall from the explanation regarding [[planning the flow of the experiment |Planning a new experiment]] that you construct **Communication Paths** that are built out of a **Transmitter**, that sends data, and one or more **Receivers**, that receive the data from the Transmitter (the video explaining this topic can be found [here](https://www.youtube.com/watch?v=tNxpwRC-oFA&list=PL9ih8XZGUM230L2IFWkTJxE5AI1E1fyD8&index=3)).

**Transmitting** components will listen on a specific port, and whenever data is received on that port it will forward that data to all of the **Receivers** that are ascribed to the same **Communication Path**. The **Receiver** components are merely an address - an IP address and a port - that the server is going to forward data to.

## Using the command
Running the component command is going to create a **Component** object, that has the following attributes:
* It is either a **Transmitter** or a **Receiver**.
* It is ascribed to a **Communication Path**.
* It is set to listen for a connection on a specific **Port**.
* It has a network protocol set - either **TCP** or **UDP**.

### The syntax for the command is as follows:
`component name component_type`  
**_name_** - the chosen name for the component.  
**_component_type_** - Defines whether the component is a Transmitter or a Receiver.  
The **TX** flag signals to the server that the component is a Transmitter, and the **RX** flag signals that the component is a Receiver.
 
```
Server v1.0.0.0: A Communication Server
        To exit, enter one of the following ['exit', 'q', 'quit']
        to read commands from a file, enter one of the following ['.read', '.r']

        Tip: At any time, add '-h' flag to the command for help.


Server> component -h
usage: Server.py component [-h] name {TX,RX} ...

positional arguments:
  name        The name of the component
  {TX,RX}
    TX      A data transmitting component
    RX      A data receiving component

optional arguments:
  -h, --help  show this help message and exit
```
### The syntax then depends on the component's type:  
**For a Transmitter**  
`component name component_type transmissionName NetworkProtocol port`  
**_transmissionName_** - The name for the new **Communication Path** to be created (Note - you always first define a Transmitter and only then Receivers for that communication path!)  
**_NetworkProtocol_** - Needs to be either **TCP** or **UDP**.  
**_port_** - A port number to listen on.  

**For example:**
```
Server> component EEG TX -h
usage: Server.py component name TX [-h] transmissionName {TCP,UDP} port

positional arguments:
  transmissionName  The name of the transmission
  {TCP,UDP}         The network protocol of the component
  port              The port the component is transmitting to

optional arguments:
  -h, --help        show this help message and exit

Server> component EEG TX P300_Calculation UDP 5050
```

**For a Receiver:**  
`component name component_type transmissionName port`  
**_transmissionName_** - The name of the existing **Communication Path** this component is going to be ascribed to.    
**_port_** - A port number to listen on.  

**For example:**  
```
Server> component Graphics RX -h
usage: Server.py component name RX [-h] {P300_CALCULATION,STIMULUS} port

positional arguments:
  {P300_CALCULATION,STIMULUS}
                        The name of the transmission to receive data from
  port                  The port the component is listening on

optional arguments:
  -h, --help            show this help message and exit

Server> component Graphics RX P300_CALCULATION 5019
```



# The Set Command
To watch the explanatory video regarding this command [click here.](https://www.youtube.com/watch?v=xBIxHX5mFKs&list=PL9ih8XZGUM230L2IFWkTJxE5AI1E1fyD8&index=5)

The Set Command, or the `.set` command, is used to set certain parameters for the server.  
### The syntax for the command is a follows:
`.set setting_name [additional parameters for setting]` 

## There are two different settings you can set with this command -    
### Logging  
All outgoing and incoming communication gets documented by the server and can be saved to log files (that reside in BCI_API\Server\Logs). Every communication path has
its own dedicated log file. It can log details in changing levels of verbosity for normal usage
and debugging.

**these levels of logging are supported by the server:**

**(-1)** None - Only exceptions will be logged  
**(0)** Normal - Includes incoming data and basic server operations  
**(1)** Extended - Includes outgoing data to each client  
**(2)** Behavior - Includes more details on the server operations when handling clients  
**(3)** Flow Event - Includes initiation and terminations of threads the server runs  
**(4)** Algorithm - Includes algorithmic operations  

To set the logging state of the server to one of the above options, use the `.set logging` command and then add the number of the logging level you want.  
i.e. `.set logging 4` or `.set logging 0`

### Hostname
The server's hostname parameter holds the IP Address of the machine the server runs on, and allows other machines to connect to the server using the hostname address.

You should set the server's hostname to one that fits the networking arrangement of your lab. If you have an internal network that connects between your different machines (with a physical ETHERNET cable for example), you would want to use your ETHERNET IP address. If your machines are set on a WiFi connection, you'll want to use your wireless WiFi IP address.

To find your computer's IP address you can use a terminal. In Windows, open CMD on the computer that is running the server and type in `ipconfig` -   
```cmd
Microsoft Windows [Version 10.0.18362.657]
(c) 2019 Microsoft Corporation. All rights reserved.

C:\Users\MY_LAB> ipconfig

...
Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::ad33:1125:d292:e2bf%22
   IPv4 Address. . . . . . . . . . . : 10.0.0.2
   Subnet Mask . . . . . . . . . . . : 255.0.0.0
   Default Gateway . . . . . . . . . :
...
```  

You'll want to search for the **IPv4 Address** parameter. Once you have found it you have the IP Address of your computer to pass to the `.set hostname` command.

**For example:**  
`.set hostname 172.29.106.94`   
`.set hostname 10.0.0.2`  

If you want to view what hostname is currently defined for your server simply type in `.set hostname` -
```
Server> .set hostname
10.0.0.2
```

# The Server Command
To watch the explanatory video regarding this command [click here.](https://www.youtube.com/watch?v=MUFJ3ACYLco&list=PL9ih8XZGUM230L2IFWkTJxE5AI1E1fyD8&index=6)

**The `server` command is used to control the operation of the server. Below are the different commands that control the server's operation using the `server` command -** 
   
`server start` - opens all communication paths, or a specific one if specified (i.e. `server start P300_COMMUNICATION`).
    
`server restart` - closes and reopens all communication paths, or a specific one if specified.    
      
`server close` - stops and closes all open communication paths, or a specific one if specified.   

`server structure` - displays the configuration of all communication paths, including Active / Not Active status of each communication path and the connectivity status of each component.     

`server status communication_path_name` - displays on screen the logs for the communication path stated with communication_path_name. Use a Keyboard Interrupt (Ctrl + C) to stop the live logging.
   
`server control communication_path_name` - starts a command line interface that allows you to send messages through a specific communication path. Type in a message and press enter to send it to all of the receivers of that communication path. Use a Keyboard Interrupt (Ctrl + C) to stop the live message sending.

# The Backdoor Command
To watch the explanatory video regarding this command [click here.](https://www.youtube.com/watch?v=4f2BV7HEhd8&list=PL9ih8XZGUM230L2IFWkTJxE5AI1E1fyD8&index=7)  

The `backdoor` command is used to open / close the backdoor option of the server, that can allow the Server Remote Control GUI to connect to the server. Read more about the Server Remote Control [[here|Server Remote Control]].    
### The command's usage:
`backdoor open port_number` - opens the backdoor option on a specific port.  
`backdoor close` - closes the backdoor option. 

# The Read Command
To watch the explanatory video regarding this command [click here.](https://www.youtube.com/watch?v=KApTNdZvB3w&list=PL9ih8XZGUM230L2IFWkTJxE5AI1E1fyD8&index=8)

the `.read` or `.r` command is used to read a set of commands from a `.config` file directly to the server. The server is then going to run each of the commands that appear in the file.  
### The command's usage:
`.read path_to_file` or `.r path_to_file` (The path can also be relative).