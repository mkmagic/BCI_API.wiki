# Introduction  
Note - The Matlab client was tested with Matlab R2015 but will probably also work with later versions.

The Matlab client resides in **BCI_API\Matlab_Client** in the file **MsgClient.m**. It contains a                                                                                                                                                                                                                                                                                                                                                                                                                                                                           class called MsgClient that is used to create objects that communicate with the server. The same class is used to create Transmitter and Receiver objects. 

If you want to use the Matlab Client in your Matlab code, import the MsgClient file - 
```Matlab
import MsgClient.*
```  
And you will then be able to use the class to create communication objects - 
```Matlab
import MsgClient.*
senderObj = MsgClient('10.0.0.1', 5555, 'EEG monitor sender');
```  

We will now explore the process of creating communication objects and using their functions to send / receive data to / from the server.

# The MsgClient Class
## Creating a MsgClient object
When initiating a MsgClient object you must provide it with parameters:  
1. The server's host (IP address) in string format.
2. A port number to connect to (according to your defined communication paths)
3. A name for the object in string format
4. (optional) A Boolean signaling whether the object should read data [asynchronously](https://www.mathworks.com/help/matlab/matlab_external/readasyncmode.html) manually (0) or continuously (1). If none is specified the data will be read manually (i.e. there will be no support for [asynchronous listening to the server](#Checking-if-data-is-received-or-reading-data-asynchronously)).

**For example:**
```Matlab
import MsgClient.*

% Create an object that will be used to send data to the server
senderObj = MsgClient('10.0.0.1', 5555, 'EEG monitor sender');

% Create an object that will be used to read data from the server asynchronously
ReceiverObj = MsgClient('10.0.0.1', 6666, 'EEG monitor listener', 1);

```  
## Connecting objects to the server  
Before you can send / receive data you must connect the object to the server (via a [TCP handshake](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#Connection_establishment)). Use the **ConnectToClient** method - 
```Matlab
import MsgClient.*
... 
% Connect objects to the server
senderObj.connectToClient();
receiverObj.connectToClient();
``` 

## Sending data to the server  
To send data to the server using a MsgClient object, use the **sendData** method. The **sendData** method takes a string as a parameter and then formats it according to the [[Server's API|Creating-clients]]. The sendData can also take a string parameter to identify the network protocol used to send the data - 'TCP' or 'UDP'. If no parameter is given the data will be sent using UDP. The method then sends the data to the server.  
**For example:**
```Matlab
import MsgClient.*
... 
senderObj.sendData('Hello all!'); % send message using the UDP protocol by default
senderObj.sendData('Hello, but with TCP!','TCP'); % send message using the TCP protocol
```

## Listening synchronously to the server
If you want to listen to the server and wait until a message is received, use the **listen** method. The listen method takes a **handlerFunc** as a parameter - which is a handle to a function that will receive the data when it is received from the server. Note that the program will not resume running until data is received! The listen method should be used when you want Matlab to wait for some data from other components in your experiment. The listen function listens using the UDP protocol.

**For example:**   
 Say we have a function called **startMonitor** that will start recording data from our EEG measuring instrument when a 'start' command is sent from another component in our experiment (perhaps when the user presses a button in a Unity game to start the experiment). Our function might look something like this:   
```Matlab
function startMonitor(msg)
    if strcmp(msg, 'start')
        % Start the EEG monitor
       ...
    else
        exit
    end
end
```  
Let's create a MsgClient object that we will use to receive data from the server -   
```Matlab
import MsgClient.*
ListenerObj = MsgClient('10.0.0.1', 7777, 'EEG monitor listener');
ListenerObj.connectToClient();
```
We will then use the **listen** method to wait for data from the server - 
```Matlab
ListenerObj.listen(@startMonitor); % Pass the handle for startMonitor
```

When data is received the **startMonitor** function will be called, and until then no the execution of the code will be paused. 

## Checking if data is received or reading data asynchronously  
You might want to set up a communication object that will be used for checking if data is received at a set interval of time and collect any data it finds. One implementation of this idea could be to check for data every time a scope callback function is called from a Simulink model. Using this method will allow you to simulate threading in Matlab. 

To check if data has been received for some MsgClient object, use the **listenAsync** method. **Make sure you defined the object to a continuous listening mode when [creating it](#Creating-a-MsgClient-object)!** The **listenAsync** returns data in string format if some data has been received, and 0 otherwise.

**For example:**
Inside the ScopeCallback function of our Simulink model we check to see if data has been received, and if so we print it to the screen - 
```Matlab
import MsgClient.*
ReceiverObj = MsgClient('10.0.0.1', 6666, 'EEG monitor receiver', 1); % Define a Receiver object that will read data asynchronously 
ReceiverObj.connectToClient();

...

function ScopeCallback(block, eventdata)
    ...
    message = ReceiverObj.listenAsync;
    if message
        disp(message);
    end
end
```
Using this method we will continuously print data that is received from the server (assume that we have set our callback function to be called every 1/256th of a second).

      