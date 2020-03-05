# Introduction
The code for the Unity client resides in the folder **BCI_API\Unity_Client**. If you want to use the Unity client in your Unity project, import the **BCI_API\Unity_Client\Resources** folder to your project's Assets folder.  
The scripts are written in C# and have been tested on **Unity version 2017.3.1** - but should also work on newer versions of Unity.

# Getting started
After you have imported the **Resources** folder to your project's **Assests** folder, you'll be able to use the **NMS Manager** tool (which stands for Network Management System).  

To open the tool, navigate to the **Window** tab of the toolbar at the top of Unity's editor - 
![](https://i.ibb.co/j341dXr/unity-window.png)  
There you will find the **NMS Manager** tool. Click on it to open it -
![](https://i.ibb.co/YZkBZSh/nms-manager.png)

The NMS Manager allows you to create Transmitter / Receiver GameObjects with ease. Let's first explore Transmitter GameObjects.

## Creating a Transmitter GameObject
Transmitter GameObjects connect automatically to the server at the start of the game (via a [TCP Handshake](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#Connection_establishment)), and can then be used to send data to the server. Recall that the server is going to forward the data to all connected Receivers on that communication path.

A **Transmitter** GameObject is merely an Empty GameObject that has a **Transmitter** Script attached to it - either a TCP Protocol Script or a UDP Protocol Script. The NMS manager allows us to create these transmitting objects with a few simple steps:

1. Create a new GameObject or select an existing one. The NMS Manager will create a Transmitter object as a **child** of the GameObject you have selected.
2. Open the NMS Manager Tool - [Window\NMS Manager].
3. At the top of the NMS Manager, select the **Transmitter** option.
4. Insert the necessary parameters - select the desired protocol (TCP \ UDP), insert the server's Host (IP) Address and the port to connect to (according to the communication paths you have defined in your server's structure). 