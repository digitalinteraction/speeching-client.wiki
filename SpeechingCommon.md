This is where all code which can be shared across multiple platforms should be kept, to be referenced by the platform-specific projects. This shared project can be split into 3 sections:

##AppData

This class contains useful functions and data which can be used from multiple platforms. For example, this is where the Save/Load functions are kept, as well as many app-wide global variables such as cache directory locations.

##ServerData

This class handles all client-server interactions, allowing the platform specific projects to send and receive data from the server with simple function calls.

##Data structures

As well as the two above classes, the common project contains many interfaces and classes which are used to deserialize the JSON data passed to and from the server into usable C#. The activity, result and feedback interfaces have been made as generic as possible to allow for easy expansion.