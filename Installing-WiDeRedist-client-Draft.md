# Installing *WiDeRedist* client

**Table of contents**
*   [Requirements](#requirements)
*   [Client-side script and config](#client-side-script-and-config)
*   [Scheduled update task](#scheduled-update-task)

----

## Requirements

Before installing the *WiDeRedist* client, the corresponding *WiDeRedist* server must be installed and running. After the server side download has been completed successfully, you can proceed installing the client as described below.

There are two software requirements which already are pre-installed on current *Windows* operating systems:

*   *Windows* 7 or higher with 32-bit or 64-bit architecture
*   *PowerShell* 2.0 or higher

[Top](#)

## Client-side script and config

The *PowerShell* script has been developed on *Windows Server 2016* and successfully tested on that operating system as well as *Windows 10* so far.

Create two directories on your system (for example):

*   `C:\Defender` (where the *Windows Defender* definitions will be stored in)
*   `C:\Tools\WiDeRedist` (the directory that contains the script files)

Download the [latest version](https://github.com/urbanware-org/wideredist/releases/latest) of the *WiDeRedist* client (`.zip` archive beginning with `wideredist-client`).

Extract the downloaded archive and copy the contents from the `client` directory

*   `DefenderUpdate.ps1` (the client-side script file)
*   `Update.ini` (the corresponding config file)
*   `WiDeRedist.ico` (a *WiDeRedist* icon in case you want to create a shortcut for the script)

to `C:\Tools\WiDeRedist`.

Edit the file `Update.ini` and adjust the network settings (web server IP address and port) for your environment.

Then, run the *PowerShell* with **administrative privileges**. Inside that shell, execute the script as follows:

```cmd
powershell -ExecutionPolicy Bypass -Command C:\Tools\WiDeRedist\DefenderUpdate.ps1
```

In case the download fails, check the configuration of the web server as well as the network settings inside `Update.ini`.

[Top](#)

## Scheduled update task

In order to automatically update the *Windows Defender* definitions, you may use the *Windows* task scheduler to setup the update cycles. Notice that the task must be executed with an account that has **administrative privileges** as well as the preference **Run whether user is logged on or not** enabled.

For the task scheduler, the command to execute requires the full path to `powershell.exe`, so it looks like this:

```cmd
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -Command C:\Tools\WiDeRedist\DefenderUpdate.ps1
```

[Top](#)