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
* [The `.set` command]
* [The `server` command]
* [The `backdoor` command]
* [The `.read` command]

# The component command
The component command is the sole command that you will use to define the structure and flow of the different communication paths for you experiment, and is therefore a command that you are likely to use a lot. Recall from the explanation regarding [[planning the flow of the experiment |Planning a new experiment]] that you construct **Communication Paths** that are built out of a **Transmitter**, that sends data, and one or more **Receivers**, that receive the data from the Transmitter.

**Transmitting** components will listen on a specific port, and whenever data is received on that port it will forward that data to all of the **Receivers** that are ascribed to the same **Communication Path**. The **Receiver** components are merely an address - an IP address and a port - that the server is going to forward data to.

## Using the command
Running the component command is going to create a **Component** object, that has the following attributes:
* It is either a **Transmitter** or a **Receiver**.
* It is ascribed to a **Communication Path**.
* It is set to to listen for a connection on a specific **Port**.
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
`component name component_type transmitionName NetworkProtocol port`  
**_transmitionName_** - The name for the new **Communication Path** to be created (Note - you always first define a Transmitter and only then Receivers for that communication path!)  
**_NetworkProtocol_** - Needs to be either **TCP** or **UDP**.  
**_port_** - A port number to listen on.  

For example:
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