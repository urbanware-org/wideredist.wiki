# *WiDeRedist* server-side exit codes

There are several return values from the server-side script to determine its status.

| Code   | Status                  | Description                                                                      |
| -----: | :---------------------: | -------------------------------------------------------------------------------- |
| 0      | :ballot_box_with_check: | Process successfully completed                                                   |
| 1      | :x:                     | No configuration file found                                                      |
| 2      | :x:                     | At least one *Microsoft Defender Antivirus* definition download link is missing  |
| 3      | :x:                     | Failed to add the given route, most likely a permission issue                    |
| 4      | :x:                     | Definition path already exists, but is not a directory                           |
| 5      | :x:                     | Access denied on (...), most likely a permission issue                           |
| 6      | :x:                     | Failed to create the definition path, most likely a permission issue             |
| 7      | :x:                     | Required tool does not seem to be installed                                      |
| 254    | :x:                     | Unexpected command-line argument given                                           |
| 255    | :information_source:    | Another instance of *WiDeRedist* is already running                              |

[Top](#)