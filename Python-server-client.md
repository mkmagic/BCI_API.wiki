# Introduction
Python modules have been implemented for communicating with the server. They allow you to set up Transmitters / Receivers directly in your Python code files, allowing you to integrate communication with the server.

# Getting started
The code for the Python based API that is used to communicate with the server resides in **BCI_API/Python_Client**, mainly in the file Client.py.  
To create Transmitter / Receiver objects for communicating with the server from python, you first must import the appropriate classes from Client.py - 
```python
from Python_Client.Client import Transmitter # For creating Transmitter objects (that send data to the server)
from Python_Client.Client import Receiver # For creating Receiver objects (that listen to the server and receive data)
```   
Let's now look at how you can set up Transmitters and Receivers.

## Transmitter objects  
Transmitter objects are socket based objects that connect to the server (via a [TCP handshake](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#Connection_establishment)), and can then be used to send data to the server. Recall that the server is going to forward the data to all connected Receivers on that communication path.   
### Setting up a Transmitter
To initialize a Transmitter object in python, create a Transmitter object and pass it the following arguments -   
1. The server's host (IP address) - a **String**  
2. The server's port to connect to (according to what you have defined in your server's [[structure|Planning a new experiment]]) - an **Integer**  
3. A name for the object - a **String**  
4. A network protocol - a **String**, either TCP or UDP  

**For example:**
```python
from Python_Client.Client import Transmitter

GuiControlSender = Transmitter('10.0.0.1', # The server's IP
                                5555, # A port to connect to
                                'GUI Control Sender', # Object's name
                                'UDP') # Protocol 
```

You then need to connect the Transmitter object to the server. Use the **connect** method to do so -   
```python
GuiControlSender.connect()
```  
Running the above code should yield the following output (provided the server is running and an appropriate structure has been set up):
```
Sent:     2020-03-04 15:09:10.220804; GUI Control Sender
Received: 2020-03-04 15:09:18.669673; connection succeeded
Connected to 10.0.0.1 : 9010
```

You can specify whether you want successful / failed connection messages to be printed as output using the __printMsgs__ option (by default is True)-
```python
GuiControlSender.connect(printMsgs=False)
```  
After you have connected the Transmitter object to the server, you can use the **send** method to send data in **String** format to the Server -   
```python
...
GuiControlSender.send('Hello everyone!')
```  
The Transmitter object will automatically format the message with the current date and time and with the symbol signaling that the data is finished - **$@$** - at the end of the message.

## Receiver objects

