In order to work with the server, each component (client) in the experiment needs to communicate with it. Several modules for Python, Matlab and Unity were already created, which you can use 'out of the box'. If you need a different component to talk with the server see the 'Other clients' section below for the required format of the messages to talk with the server.

## Python Client
To learn how to communicate with the server using Python, [[click here.|Python client]]

## Matlab Client
To learn how to communicate with the server using Matlab, [[click here.|Matlab client]] 

## Unity Client
To learn how to communicate with the server using Unity, [[click here.|Unity client]]

## Other clients - how to communicate with the server
In order to make the server support as many components as possible, we have defined a Socket based API. The API defines that every message is sent in the following format (after it is converted to bytes):

[Timestamp];[Data]$@$

**For example:**  
2020-03-05 15:07:58.683942;Hello Everyone!$@$

To start communicating with the server, a component needs to first send a timestamp with any data - via TCP protocol - that is used in order to open a new communication and for temporal synchronization. Any component following this API can send and receive data in an experiment.

**A welcome message for example:**  
2020-03-05 15:07:58.675645;P300 Surprise Receiver