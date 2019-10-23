# Creating a custom communication server for your experiment
In order to build an experiment that combines various measuring instruments and different software, communication paths between the components need to be set up and allow for fast and safe data transfer. In order to achieve that, you can use the custom Server API that will allow you to construct and manage communication paths between components with ease.

## Starting up the server
Starting up the server is extremely straightforward. 
First, Clone the **BCI_API** repository onto your machine. Then, using a terminal or command prompt, navigate to the path where you have cloned the repository into. Navigate to the folder named **Server** and then type **run** into the terminal and press enter. The server will run and you will be presented with its personal API.

![](https://i.ibb.co/rpM8FvB/server-run.png)

### Troubleshooting
1. Make sure you navigated to the correct path! **BCI_API\Server**
2. Make sure you have a version of Python 3 installed on the machine and that it appears in the PATH system variable so that command prompt can access it.
3. If you get an error message regarding a missing package, use **pip install package_name** to install it.