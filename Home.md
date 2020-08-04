Cortex-Debug is an extension to add debugging capabilities for ARM Cortex-M devices to Visual Studio Code.

## Launch Configuration

### Supported Debug Servers/Probes

* Segger J-Link GDB Server ([https://www.segger.com/](https://www.segger.com/products/debug-probes/j-link/tools/j-link-gdb-server/about-j-link-gdb-server/)) ([https://wiki.segger.com/J-Link_Visual_Studio_Code](https://wiki.segger.com/J-Link_Visual_Studio_Code))
* PE-Micro GDB Server (http://www.pemicro.com)
* Texane's St-Link Utils (https://github.com/stlink-org/stlink)
* Black Magic Probe Embedded GDB server (https://github.com/blacksphere/blackmagic/wiki)
* PyOCD (https://github.com/mbedmicro/pyOCD)
* OpenOCD (Note: For OpenOCD we recommend building your own install from source or using the versions from https://github.com/gnu-mcu-eclipse/openocd/releases as the last official release is very out-dated)
* QEMU Emulated Environment

### Publications with configuration examples you may find useful
* [VSCode ARM Cortex-M debugging](https://higaski.at/vscode-arm-cortex-m-debugging/)
* [Cortex-Debug for Visual Studio Code](https://lonesometraveler.github.io/2020/03/27/debug.html)
* [Cortex-debug debugger introduction](https://blog.csdn.net/qq_40833810/article/details/106713462)
* [A Deep Dive into ARM Cortex-M Debug Interfaces](https://interrupt.memfault.com/blog/a-deep-dive-into-arm-cortex-m-debug-interfaces)
* [How to use VSCode to build a SIG MESH development environment](https://www.programmersought.com/article/45004258269/)