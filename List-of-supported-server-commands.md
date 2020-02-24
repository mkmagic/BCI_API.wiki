Before we delve into the various commands the server supports, remember that whenever a command's function is unknown to you, adding the `-h` flag after typing the name of the command will present the explanation of the command and the parameters you must give the command when running it.

Another important note is that as a rule of thumb, I recommend you strive to construct your experiments such that not much (and preferably nothing at all) needs to change in the structure  of communications between each run of the experiment. That way you can write a `.config` file that contains a list of commands and feed it into the server without needing to type in commands manually. Constructing the flow and structure of your experiment is covered in [[this section of the wiki. |Planning a new experiment]]

## Table of contents - Server Commands
* [The `component` command](#The-`component`-command)
* [The `.set` command]
* [The `server` command]
* [The `backdoor` command]
* [The `.read` command]

## The `component` command
