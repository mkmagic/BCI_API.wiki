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
Transmitter objects connect to the server (via a [TCP handshake](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#Connection_establishment)), and can then be used to send data to the server. Recall that the server is going to forward the data to all connected Receivers on that communication path.   
### Setting up a Transmitter
To initialize a Transmitter object in python, create a Transmitter object and pass it the following arguments -   
1. The server's host (IP address)
2. The server's port to connect to (according to what you have defined in your server's structure)