Cortex-Debug is an extension to add debugging capabilities for ARM Cortex-M devices to Visual Studio Code.

## Launch Configuration

### Supported Debug Servers/Probes

* Segger J-Link GDB Server ([https://www.segger.com/](https://www.segger.com/products/debug-probes/j-link/tools/j-link-gdb-server/about-j-link-gdb-server/)) ([https://wiki.segger.com/J-Link_Visual_Studio_Code](https://wiki.segger.com/J-Link_Visual_Studio_Code)). Make sure you use the JLinkGDBServerCL.exe or JLinkGDBServerCLexe and not the GUI versions
* STMicroelectronic's ST-LINK GDB server supplied as part of the [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) ([https://www.st.com/resource/en/user_manual/dm00613038-stm32cubeide-stlink-gdb-server-stmicroelectronics.pdf](https://www.st.com/resource/en/user_manual/dm00613038-stm32cubeide-stlink-gdb-server-stmicroelectronics.pdf))
* PE-Micro GDB Server (http://www.pemicro.com)
* Texane's St-Link Utils (https://github.com/stlink-org/stlink)
* Black Magic Probe Embedded GDB server (https://github.com/blacksphere/blackmagic/wiki)
* PyOCD (https://github.com/mbedmicro/pyOCD)
* OpenOCD (Note: Please use the latest version, 0.11.0 when writing this, [prebuilt binaries for windows](https://github.com/ntfreak/openocd/releases/tag/v0.11.0))
  * Many vendors (ST, Cypress/Infineon) ship their own modified versions of OpenOCD. You must use their version to be fully compatible with their devices
* QEMU Emulated Environment

### Publications with configuration examples you may find useful
* [VSCode ARM Cortex-M debugging](https://higaski.at/vscode-arm-cortex-m-debugging/)
* [Cortex-Debug for Visual Studio Code](https://lonesometraveler.github.io/2020/03/27/debug.html)
* [Cortex-debug debugger introduction](https://blog.csdn.net/qq_40833810/article/details/106713462)
* [A Deep Dive into ARM Cortex-M Debug Interfaces](https://interrupt.memfault.com/blog/a-deep-dive-into-arm-cortex-m-debug-interfaces)
* [How to use VSCode to build a SIG MESH development environment](https://www.programmersought.com/article/45004258269/)
### How to build current OpenOCD version on Windows?
It is actually quite simple.
1. Download and install **MSYS2**, strictly follow all step-by-step package install instructions from https://www.msys2.org
1. Run **MSYS2 MSYS** app and:
    * install LIBUSB package: `pacman -S mingw-w64-x86_64-libusb`
    * install Git package: `pacman -S git`
1. Run **MSYS2 MinGW 64-bit** app and execute:
    * `git ls-remote --tags git://git.code.sf.net/p/openocd/code`  
    to find the latest (pre)released OpenOCD version
    * `git clone --depth 1 --branch v0.11.0 git://git.code.sf.net/p/openocd/code`  
    replace `v0.11.0`  with the version you would like to build,  
    omit the `--branch <tag>` part to get daily build version
    * `cd code`
    * `./bootstrap`
    * `contrib/cross-build.sh`
1. Build output can be found in the **code/-root/usr** directory.
1. Download libusb from https://libusb.info, from the archive file copy **MinGW64\dll\libusb-1.0.dll** to the folder containing just built **openocd.exe**