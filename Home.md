# ***WiDeRedist*** <img src="https://raw.githubusercontent.com/urbanware-org/wideredist/master/wideredist.png" alt="WiDeRedist logo" height="48px" width="48px" align="right"/>

**Table of contents**
*   [Documentation](#documentation)
*   [Return codes](#return-codes)
*   [Required update for old versions](#Required-update-for-old-versions)

----

## Documentation

### Installing *WiDeRedist*

*   [Server side](Installing-wideredist-server)
*   [Client side](Installing-wideredist-client)

### Updating *WiDeRedist*

*   [Server side](Updating-wideredist-server)
*   [Client side](Updating-wideredist-client)

[Top](#)

## Return codes

The scripts offer various ways to check their status.

### Server-side script

There are several return values of the server-side script.

| Code   | Status               | Description                                                          |
| -----: | :------------------: | -------------------------------------------------------------------- |
| 0      | :heavy_check_mark:   | Process successfully completed                                       |
| 1      | :x:                  | No configuration file found                                          |
| 2      | :x:                  | At least one *Windows Defender* definition download link is missing  |
| 3      | :x:                  | Failed to add the given route, most likely a permission issue        |
| 4      | :x:                  | Definition path already exists, but is not a directory               |
| 5      | :x:                  | Access denied on (...), most likely a permission issue               |
| 6      | :x:                  | Failed to create the definition path, most likely a permission issue |
| 7      | :x:                  | Required tool does not seem to be installed                          |
| 255    | :information_source: | Another instance of *WiDeRedist* is already running                  |

### Client-side script

#### Exit codes

There are only a few exit codes in the client-side script. These were derived from those of the server-side script and are not related to the [event IDs](#event-ids).

| Code   | Status               | Description                                                                                           |
| -----: | :------------------: | ----------------------------------------------------------------------------------------------------- |
| -1     | :x:                  | All downloads failed, so starting the update process does not make any sense                          |
| 0      | :heavy_check_mark:   | Process successfully completed                                                                        |
| 1      | :x:                  | Process failed (update failed regardless of the download status)                                      |                                
| 2      | :warning:            | Process successful even though some definitions could not be downloaded (outdated definitions)        |
| 255    | :information_source: | Another instance of the *WiDeRedist* client is already running                                        |

#### Event IDs

The client-side script also writes its events into the *Windows* event log. 

| ID     | Status               | Description                                                                                           |
| -----: | :------------------: | ----------------------------------------------------------------------------------------------------- |
| 100    | :heavy_check_mark:   | Process successfully completed                                                                        |
| 101    | :information_source: | Update for *WiDeRedist* available                                                                     |
| 102    | :information_source: | Another instance of the *WiDeRedist* client is already running                                        |
| 109    | :x:                  | Process failed (update failed regardless of the download status)                                      |
|        |                      |                                                                                                       |
| 121    | :warning:            | Config key inside config file is does not exist                                                       |
| 129    | :warning:            | Config file is missing                                                                                |
|        |                      |                                                                                                       |
| 131    | :warning:            | Download of a definition file failed                                                                  |
| 132    | :information_source: | Download of 32-bit platform definition files skipped                                                  |
| 138    | :warning:            | At least one download of a definition file failed                                                     |
| 139    | :x:                  | All downloads of the definition file failed                                                           |
|        |                      |                                                                                                       |
| 141    | :warning:            | Setting *Windows Defender* preferences failed                                                         |
| 149    | :x:                  | Definition update of *Windows Defender* failed                                                        |

[Top](#)

## Required update for old versions

In order to be able to continue using *WiDeRedist*, at least version **1.2.0** must be installed as all versions below do not work anymore. Nevertheless, installing the <a href="https://github.com/urbanware-org/wideredist/releases/latest">latest version</a> is recommended.

The reason why old versions do not work properly (or at all) is actually quite simple.

In those versions the issue lies inside the server-side script file. When running the server-side script, it usually returns that the downloads have been completed successfully if so.

Even though the downloads succeeded, some of the downloaded files are only a few kilobytes in size and therefore useless. The reason why the download is incorrectly considered successful is that `wget` downloads the wrong file, which succeeds.

Before version 1.2.0, the definition files were downloaded from *Microsoft* using `wget` without giving any special arguments which has worked fine. Meanwhile the *Microsoft* servers do not seem to accept the default `wget` user agent string (e.g. `Wget/1.20.3 (linux-gnu)`) anymore.

Instead of returning an HTTP error, the server redirects to a web page which tells that the user agent is missing. Therefore, `wget` downloads that HTML file instead of any definition file. So, it fetches the wrong file which succeeds and this leads to the incorrect output.

Newer versions of *WiDeRedist* provide a corresponding user agent string which fixes the problem. If necessary, the string can be modified inside the server-side config file. There also is a file size verification of the downloaded files.

However, it is recommended to run either the server-side or client-side script manually once in a while. Since version 1.2.9 both of the scripts return if a newer version is available.

[Top](#)