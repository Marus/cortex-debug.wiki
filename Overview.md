It may be helpful if you understand what Cortex-Debug does and some of the things under the hood. Unlike other IDEs (which VSCode is not), there are not a whole lot of dialog boxes to get a birds-eye view of the process. But there is a lot of flexibility built in, but perhaps rarely needed.

First, we start with some terminology:

### VSCode, and its role
We all know this one. It is the editor that hosts many useful extensions specializing in various aspects of SW development. But there are rules (enforced via APIs and protocol specifications) and conventions that extensions that have to follow to play in the VSCode sandbox. One of these is a debug protocol. VSCode provides the buttons, menus, panes, etc. and in limited areas allows extensions to add to those. VSCode also orchestrates (not implements) the debugging process. We as a debugging extension provide implementations and also provide data to present in the Variables, Watch, Call Stack, etc. windows. Such windows are drawn and the UI is managed by VSCode. VSCode communicates with a debug extension like Cortex-Debug using the [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/specification)

### GDB, the debugger
While we may call ourselves a debugger, we are not. We are a front-end to the real debugger which is GDB. It knows a lot about executable (ELF or other formats) files, how to set breakpoints, run, step, continue, etc. We translate actions on your buttons, mouse clicks into something gdb can handle and provide you responses. GDB's have special languages to talk to the front end using [GDB machine interface](https://sourceware.org/gdb/onlinedocs/gdb/GDB_002fMI.html) and to the server using the [GDB Remote Serial Protocol](https://sourceware.org/gdb/onlinedocs/gdb/Remote-Protocol.html)

### GDB-server
You may know them as OpenOCD, pyOCD, JLinkGDBServer, STLinkServer, etc. GDB by itself does not know anything about your device. It does know what an ARM architecture looks like but has no clue about much else. It relies on a program called gdb-server that provides that knowledge and services. Among services, the gdb-server helps create a breakpoint. GDB knows the instruction-address of the breakpoint but does not know how to actually create a breakpoint in the device (especially for a FLASH-based device, which registers to set, etc.) GDB does not know how to load (program) the device with the executable file. It asks the gdb-server to load the program for it by giving the gdb-server address(es) and relevant data.

GDB-servers are typically enhanced by device vendors by providing their specific algorithms and methods. GDB-serves typically communicate with hardware with USB/Serial/other connections. The gdb-server can also be anywhere so long as there is a a network connection to it. GDB can talk to the gdb-server over any of those methods.
### Cortex-Debug
That is this extension. We tie all the of above together and present it to you as a visual debugger. Cortex-Debug only really talks to GDB but it does start the gdb-server and connects GDB and the gdb-server to each other so they can talk. Cortex-Debug NEVER talks to the GDB-server (so far)

![](images/overview/data-flow.png)
