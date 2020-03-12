# Introduction
The code for the Unity client resides in the folder **BCI_API\Unity_Client**. If you want to use the Unity client in your Unity project, import the **BCI_API\Unity_Client\Resources** folder to your project's Assets folder.  
The scripts are written in C# and have been tested on **Unity version 2017.3.1** - but should also work on newer versions of Unity.


* [Getting started](#Getting_started)
* [Creating a Transmitter GameObject](#Creating_a_Transmitter_GameObject)
* [Using the Transmitter GameObject](#Using_the_Transmitter_GameObject)
* [Creating a Receiver GameObject](#Creating_a_Receiver_GameObject)
* [Creating Message Handler Scripts](#Creating_Message_Handler_Scripts)

# Getting started
After you have imported the **Resources** folder to your project's **Assests** folder, you'll be able to use the **NMS Manager** tool (which stands for Network Management System).  

To open the tool, navigate to the **Window** tab of the toolbar at the top of Unity's editor - 
![](https://i.ibb.co/j341dXr/unity-window.png)  
There you will find the **NMS Manager** tool. Click on it to open it -
![](https://i.ibb.co/YZkBZSh/nms-manager.png)

The NMS Manager allows you to create Transmitter / Receiver GameObjects with ease. Let's first explore Transmitter GameObjects.

## Creating a Transmitter GameObject
Transmitter GameObjects connect automatically to the server at the start of the game (via a [TCP Handshake](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#Connection_establishment)), and can then be used to send data to the server. Recall that the server is going to forward the data to all connected Receivers on that communication path.

A **Transmitter** GameObject is merely an empty GameObject that has a **Transmitter** Script attached to it - either a TCP Protocol Script or a UDP Protocol Script. The NMS manager allows us to create these transmitting objects with a few simple steps:

1. Create a new GameObject or select an existing one.
2. Open the NMS Manager Tool - [Window\NMS Manager].
3. At the top of the NMS Manager, select the **Transmitter** option.
4. Insert the necessary parameters - select the desired protocol (TCP \ UDP), insert the server's Host (IP) Address and the port to connect to (according to the communication paths you have defined in your server's structure). 
5. Click **create**. A GameObject called NmsTransmitter will be created as a child of the GameObject you selected in stage 1.   

## Using the Transmitter GameObject
When you run your Unity project, all network components will automatically try to connect to the server, and will print an error if they fail. **So be sure the server is running and was started (by executing "server start") and that communication paths have been set up before you run your Unity project!**

To send messages to the server using the NmsTransmitter object, you can use the **sendMessage** function of the class NmsTcpTransmitter / NmsUdpTransmitter that is attached to your NmsTransmitter object. The function takes a **msg** argument that is of type **NmsProtocolHandler.NmsMessage** and sends it to the server using the hostname and port that are defined in the script's parameters.  

For example, you can follow these steps:

1. Select the GameObject you have created above and under the "Inspector" tab select "Add Component" -> "New Script" -> Fill in a name for the script (e.g. TestTransmitter) -> Click "Create and Add".
2. Double click on the name of the script and the script will open in a separate window (depending on the editor defined in your Unity installation).

The script will look similar to this:
```c#
using System.Collections;
using UnityEngine;

public class TestTransmitter : MonoBehaviour {

	// Use this for initialization
	void Start () {
		
	}
	
	// Update is called once per frame
	void Update () {
		
	}
}
```  

3. If you want, for example, to make the object send a message to the server each time a key is pressed in the game, insert the following code under the Update function:

```c#
using System.Collections;
using UnityEngine;

public class TestTransmitter : MonoBehaviour {

	// Use this for initialization
	void Start () {
		
	}
	
	// Update is called once per frame
	void Update () {
		if (Input.anyKeyDown) {
			// Create a message - with the data being 'hello'
			NmsProtocolHandler.NmsMessage Hello = new NmsProtocolHandler.NmsMessage("Hello"); 
			// Find our NmsTransmitter Object, then using the NmsUdpTransmitter component send our message.
			GameObject.Find("NmsTransmitter").GetComponent<NmsTcpTransmitter>().sendMessage(Hello);
		}

	}
}
```  

4. Now you can run and start the server and the [[gui|Server Remote Control]], then run the Unity game. When you press a key while in the Unity game you should see the message in the server's gui.


**Note:** it is advised that instead of searching directly for "NmsTransmitter" you instead find its parent object and then search its children, as you may have multiple NmsTransmitter objects spanning your project. Alternatively, you can change the name of the NmsTransmitter GameObject to whatever you want, and give each transmitter a unique name.

## Creating a Receiver GameObject
Receiver GameObjects connect automatically to the server at the start of the game (via a [TCP Handshake](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#Connection_establishment)), and then listen to messages from the server. Whenever a message is received, a user-defined **Message Handler** function is executed on the data ??? that was received (using [threading](https://docs.microsoft.com/en-us/dotnet/api/system.threading.thread?view=netframework-4.8)).

To create a Receiver GameObject follow the exact steps detailed for [creating a Transmitter GameObject](#Creating-a-Transmitter-GameObject), but instead of selecting a "Transmitter" make sure you select "Receiver" at the top. In addition, you must select a GameObject that has a [Message Handler script](#Creating-Message-Handler-Scripts) attached to it (using the tiny circle to open a selection box) - 

![](https://i.ibb.co/BLLcyqX/receiver.png)

## Creating Message Handler Scripts
Message Handler scripts are scripts that inherit from the **MessageHandler** class. They have an overriding function called **Proccess** that take an argument of type **NmsProtocolHandler.NmsMessage**. After attaching the specific Message Handler script you have built to a GameObject, that GameObject will become a MessageHandler GameObject and you'll be able to select it in the NMS Manager window when creating a Receiver GameObject.

**For example:**  
We have created a GameObject called MessageHandler that has a script called DebugMessageHandler.cs attached to it - 

![](https://i.ibb.co/RCb1VHf/messagehandler.png)  

Let's examine the DebugMessageHandler.cs script:  
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class DebugMessageHandler : MessageHandler // Inherit from MessageHandler
{

	public override void Proccess(NmsProtocolHandler.NmsMessage message) // Override the Proccess function
	{
		Debug.Log (message.Message); // Print the data to the console 
	}
}

```
**Note:** use the .Message attribute of objects of type NmsProtocolHandler.NmsMessage to get the data in string format.