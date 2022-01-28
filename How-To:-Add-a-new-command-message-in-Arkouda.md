## Goal
This article will walk through the basic steps of adding a new `client <---> server` command and message response to Arkouda.  At its conclusion you should have a general idea of how to add new server functionality and wire its invocation into the python client.

## Story
Let's start with a basic scenario where a `CarEntry` was recently added to the server as a complex object. This means we have a stateful object persisted in memory over on the server that we can interact with in various ways.  Let's assume our entry/object has
* Mileage - number of miles on the odometer
* Color

We will also assume the creation of our new `CarEntry` has already been implemented and we want to add a new command which changes/updates the `Color` of the car.

## Pieces
We have a number of pieces in play and a number of areas in the code where we will need to update.

#### Client side
In the python, client-side code we'll assume we have a `cars.py` with a `class Car` in it.  Our job is to add a new function to this class which will set the color of the car entry stored on the server.  Let's call this new function `set_color(color:str)`
```python
class Car:
  # ... initialization code etc.

  def set_color(color:str):
    pass
    # Here is where we will need to add the code for sending the new color over to the server
```

#### Server side
In general our current pattern (subject to change!) is that we have a module containing all of the code related to the handling & operations we would perform to our server side object.  Depending on how complex the code is sometimes we break the module into separate components and sometimes we keep it contained in a single module.  Our convention for naming modules related to commands and message passing is to name it after the object with the `Msg` suffix.  In our case here we are going to call it `CarMsg`.  (If you are adding functionality to an existing server object/class/entry look for a corresponding *Msg module.)

Let's assume we have a file which already exists in the Arkouda server code section named `src/CarMsg.chpl`. This is the file where we are going to add our new command and message response code.
```chpl
module CarMsg {

    proc setCarColorMsg(cmd:string, payload:string, st:borrowed SymTab): MsgTuple throws {
        // This is the code we are going to add.
        // We'll discuss the message signature after we understand more of the pieces
    }
}
```

#### Server-side Wiring
Ok, we have modules and classes on both the client & server side code where we are going to write our new code, but we need to understand some of the other layers before we write our code. (NOTE: Some of the components we'll list here are a bit outside the scope of this how-to so we may not go into depth on each of the them.)

* `MultiTypeSymEntry.chpl` - This is where the Symbol Entry definitions and types live. If you're implementing a new Complex entry on the server you will need to put it here. For our story we are assuming a `CarEntry` already exists here.
* `MultiTypeSymbolTable.chpl` - Contains the code for our Symbol Table (`SymTab`) which holds the references to our named objects in memory. Generally there are convenience functions for retrieving our entry by name/id and casting it to the proper type; we will assume this already exists as `getCarEntry`.
* `CarMsg.chpl` - This is where our `CarMsg` module lives and where we plan to add our new `setCarColorMsg`.
* `CommandMap.chpl` - This is the pseudo __Dependency Injection__ piece introduce in our shift to a more modular, configurable build. This contains the code which makes it possible to bind our string command (i.e. `setCarColorCmd`) to the function executing our car color update.
* `arkouda_server.chpl` - This is the code which contains our main run-time loop.  When we start an arkouda server process, this is the where the code execution begins and is where we route command strings to their respective functions stored in our `CommandMap`.
* `ServerModules.cfg` - With our modular build process, this is where we configure which modules will be included. We will assume our `CarMsg` module is already listed in this file.
* `Message.chpl` - This contains the definition of our `MsgTuple` record which is the response object passed back to the client.

There are 2 flows of control we should keep in mind: 1. server startup and 2. command routing and processing

##### Server startup and Command registration
Our first flow of control is server start up which is how our command gets registered with the server; understanding how this happens will help us understand where/why we need to put our new code.
1. When the `arkouda_server` starts it enters the `main` procedure and invokes the `registerServerCommands()` procedure.
2. `registerServerCommands()` manually registers some of our base commands, but more importantly invokes the `doRegister()` function.  We need to take a brief diversion here.
  - When we built/compiled the server code there was a dynamic code generation process which took place behind the scenes.  A python script named `serverModuleGen.py` was run which reads the `ServerModules.cfg` file and generates a Chapel file named `ServerRegistration.chpl`
  - `ServerRegistration.chpl` is where the `doRegister()` procedure is defined and it is responsible for importing modules and invoking their `registerMe()` procedure.
  - The `registerMe()` procedure defined in each module is where the string command-name and corresponding function is added to the `CommandMap` which acts as a basic routing table.

##### Server command routing & processing
1. In `arkouda_server`, once the `registerServerCommands()` procedure completes we enter the main server loop where our server awaits incoming messages over a ZeroMQ socket.  For each message received we parse it for a `cmd` and `payload`
2. For each command request received from the client, we parse the message for a command name `cmd` and arguments which we call the `payload`.
3. With the `cmd` name parsed control enters the `select cmd {}` section where we route execution to the appropriate procedure based on the string literal `cmd`. For our purposes of the `setCarColorCmd` it should now reside in the `CommandMap`. After the server tests for a core set of commands, it then looks in the `CommandMap` for the dynamically registered commands and executes the corresponding function; in our case this will be `setCarColorMsg`.

##### Recap
To recap:  During compilation, a Chapel file is dynamically generated based on `ServerModules.cfg` which contains the code to import modules and invoke their registration code.  The file named `ServerRegistration.chpl` is imported and invoked when the `arkouda_server` process is started. When execution enters the main message passing loop in `arkouda_server` commands are received over a ZMQ socket and looked up in our `CommandMap` which serves as a basic routing table for commands to functions.  By convention most functions are named `<cmdName>Msg`.  The `Msg` function is invoked which executes our code which usually manipulates a server-side object and returns the results of the requested operation as a `MsgTuple`.  By convention, the result is usually a json formatted response which the `client` will parse and act on accordingly.



We will bind our string literal command name `setCarColorCmd` to our function `CarMsg.setCarColorMsg`