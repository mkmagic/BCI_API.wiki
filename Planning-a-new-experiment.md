## Planning the flow of the experiment
First, you will need to figure out the components used in the experiment.
Components consist of measuring devices, software components that process or create
data, a game environment that interacts with the subject, etc.

You then must plan how the data should between the components, and define that flow in a
simple configuration file. The configuration file defines communication paths between the
components. One component **creates data**, and other components are **client of that data**.
You can imaging a communication path as a way for a component to broadcast data to
other components like a radio station.

![](https://i.ibb.co/D8TpFzb/communication-paths-server.png)

The server provides a simple, socket based, API for sending or receiving data. Using a
socket based API allows the server to work with a very wide range of components. In addition to that, the BCI_API repository includes files for easy integration with common programming languages used to construct psychophysical experiments - Python, Matlab, and Unity. More on that can be read on the pages regarding integration with [[Python|Integration with Python]], [[Matlab|Integration with Matlab]], and [[Unity|Integration with Unity]].

For example, let's imagine you wanted to construct an experiment that tests whether or not different shapes and colors
attract different attention from people. This experiment displays shapes of different colors
to a subject, while tracking the subject’s eye focus on the screen and his brain activity. Planning the flow between the different components in the experiment might look something like this - 

![](https://i.ibb.co/h7pHL01/colors-experiment.png)

After you have planned the flow of your experiment, you can use the [server's users interface](#The-user-interface) to define the various communication paths or, alternatively, you can create a [configuration file](#Creating-configuration-files-for-your-experiment) for your experiment with commands the server's UI recognizes and have the server execute all commands from the file, to reduce typing time and redundancy. We will explore both options.
