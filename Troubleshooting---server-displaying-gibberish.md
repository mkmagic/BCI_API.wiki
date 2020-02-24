If you run the server and get an output that looks like in this image, simply follow the steps below.

![](https://i.ibb.co/7C7YcfJ/Server-gibberish.png)

These steps will install the **Ansicon** package that handles presentation of ANSI characters in the CMD terminal. 
1. [Download ansicon](http://adoxa.altervista.org/ansicon/) (Or alternatively, clone the [ansicon repository](https://github.com/adoxa/ansicon) directly).
2. Unzip the files to a permanent location. One such place could be inside BCI_API\Server - create a new folder called ansicon.
3. Open CMD and navigate to the path where you have unzipped the files. Depending on the type of your machine (32 bit or 64 bit), navigate to x86 or x64, respectively. 
```cmd
C:\BCI_API\Server> cd ansicon
C:\BCI_API\Server\ansicon> cd x64
```
4. Type `ansicon -i` to install.
```cmd
C:\BCI_API\Server\ansicon\x64> ansicon -i
```
5. You can now repeat the stages mentioned above in [[Starting up the server|The BCI_API Server#Starting-up-the-server]] and the server should display the correct output:

![](https://i.ibb.co/rpM8FvB/server-run.png)
