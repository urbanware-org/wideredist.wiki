# *WiDeRedist* client-side exit and status codes

**Table of contents**
*   [Exit codes](#exit-codes)
*   [Event IDs](#event-ids)

----

## Exit codes

There are only a few exit codes in the client-side script. These were derived from those of the server-side script and are not related to the [event IDs](#event-ids).

| Code   | Status                  | Description                                                                                           |
| -----: | :---------------------: | ----------------------------------------------------------------------------------------------------- |
| -1     | :x:                     | All downloads failed (starting the update process does not make any sense)                            |
| 0      | :ballot_box_with_check: | Process successfully completed                                                                        |
| 1      | :x:                     | Process failed (update failed regardless of the download status)                                      |                                
| 2      | :warning:               | Process successful even though some definitions could not be downloaded (outdated definitions)        |
| 255    | :information_source:    | Another instance of the *WiDeRedist* client is already running                                        |

### Event IDs

The client-side script also writes its events into the *Windows* event log. 

| ID     | Status                  | Description                                                                                           |
| -----: | :---------------------: | ----------------------------------------------------------------------------------------------------- |
| 100    | :ballot_box_with_check: | Process successfully completed                                                                        |
| 101    | :information_source:    | Update for *WiDeRedist* available                                                                     |
| 102    | :information_source:    | Another instance of the *WiDeRedist* client is already running                                        |
| 109    | :x:                     | Process failed (update failed regardless of the download status)                                      |
|        |                         |                                                                                                       |
| 121    | :warning:               | Config key inside config file is does not exist                                                       |
| 129    | :warning:               | Config file is missing                                                                                |
|        |                         |                                                                                                       |
| 131    | :warning:               | Download of a definition file failed                                                                  |
| 132    | :information_source:    | Download of 32-bit platform definition files skipped                                                  |
| 138    | :warning:               | At least one download of a definition file failed                                                     |
| 139    | :x:                     | All definition file downloads failed                                                                  |
|        |                         |                                                                                                       |
| 141    | :warning:               | Setting *Microsoft Defender Antivirus* preferences failed                                             |
| 149    | :x:                     | Definition update of *Microsoft Defender Antivirus* failed                                            |

[Top](#)