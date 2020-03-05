# Introduction
Python modules have been implemented for communicating with the server. They allow you to set up Transmitters / Receivers directly in your Python code files, allowing you to integrate communication with the server.

This is useful for example in the following cases:
* You have a gui or another code in Python that manages or controls the experiment.
* You have a hardware component in your experiment that needs to talk with the server. In that case you can create a Python code to mediate this communication (e.g. EEG amplifier - server, eye tracker - server).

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
                                9010, # A port to connect to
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
Receiver objects are socket based objects that connect to the server and then listen for incoming data. Note that each instance of a Receiver object runs on a different [Thread](https://docs.python.org/3/library/threading.html), since it is listening constantly to the server. When data is received, The Receiver object feeds it to a user-written **Handler function** that is executed whenever data is received by that object.  
### Setting up a Receiver
Initializing a Receiver object is very similar to the way you initialize a Transmitter object -  
```python
from Python_Client.Client import Receiver

P300_Surprise_Receiver = Receiver('10.0.0.1', # The server's IP
                                9011, # A port to connect to
                                'P300 Surprise Receiver', # Object's name
                                'UDP') # Protocol 
```  
You connect the Receiver object to the server like we covered earlier -   
```python
P300_Surprise_Receiver.connect()
```  

To start listening in on the server for incoming data you use the **listen** method of the object. You must provide it with the name of a function that will act as the **Handler function** for the incoming data. The data is passed to the function as a tuple (time, data). For example:  
```python
from Python_Client.Client import Receiver

def show(incoming_data): # Our Handler function to print the incoming data
    print('The time the message was sent: ' + incoming_data[0])
    print('The data is: ' + incoming_data[1])

P300_Surprise_Receiver = Receiver('10.0.0.1',
                                  9011,
                                  'P300 Surprise Receiver',
                                  'UDP')

P300_Surprise_Receiver.connect() # Connect object to server

P300_Surprise_Receiver.listen(show) # Listen for incoming messages
```   
After connecting the object to the server and sending a message to the appropriate communication path we get the following output:  
```
Sent:     2020-03-04 15:35:03.916887;P300 Surprise Receiver
Received: 2020-03-04 15:35:12.413640; connection succeeded
Connected to 10.0.0.1 : 9011
The time the message was sent: 2020-03-04 15:35:06.621737
The data is: Hello everyone!
```
 
 
