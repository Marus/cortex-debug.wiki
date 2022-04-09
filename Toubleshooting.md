*Please read this page* We are just one or two people who maintain this extension for FREE and we have other day jobs. We don't have sponsors and we don't want them right now. If you can help yourselves, you can help us focus on more fundamental things (like live expressions, better memory views, RTOS views, etc.). So please read the docs we have on this Wiki as well as contribute to it. We are super grateful to those who can help improve things. Also, please ask your Silicon vendor (ST, NXP, etc.) to participate and help support their devices/customers specific issues.

# Debug session does not start as expected
So many things that can go wrong here since so many different software programs and hardware probes are involved
<details>
<summary>Simple things with physical setup</summary>
Let's get some of the most simple things out of the way -- happens to the smartest people. Make sure the board is powered on and plugged into the right USB port (both on host and the board). Try the reset button if one exists. Try unplugging and re-plugging the board back in.
</details>

<details>
<summary>Unable to start the gdb-server (OpenOCD, JLinkGDBServerCLExe, STLink gdb server, etc.) properly</summary>
If you are using OpenOCD, <b>be extra careful</b>. First, use the latest. Just any random (version does not matter) OpenOCD does not work even those packaged with xPack or Linux/Homebrew/Macports packages.

Make sure the path to the gdb-server is correct. The executable should be found either in your PATH (easiest if you can do that) or use one of the Cortex-Debug User or Workspace settings to set the path. For instance, your JLink server path
    <img width="1078" alt="image" src="https://user-images.githubusercontent.com/41269583/162546894-905e81f5-2a30-42d8-a0a1-68df68bc5e11.png">
</details>

