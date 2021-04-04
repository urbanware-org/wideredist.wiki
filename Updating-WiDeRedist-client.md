# Updating *WiDeRedist* client

**Table of contents**
*   [Check for updates](#check-for-updates)
*   [Update the client manually using the archive from *GitHub*](#update-the-client-manually-using-the-archive-from-github)
*   [Update the client manually using the *WiDeRedist* server](#update-the-client-manually-using-the-wideredist-server)

----

## Check for updates

If not explicitly disabled, the *WiDeRedist* server automatically checks for an update every time it is downloading definitions.

In case there is one, the new version number will be written into the file `version.dat` on the web server, that is also being read by the client-side script which shows a notice if a newer version is available.

So, no matter which of the scripts you start manually (recommended once in a while), you can see if there is an update available. Otherwise there is no update related output at all.

:warning: Always backup the client-side script and the config file **before** performing an update!

[Top](#)

## Update the client manually using the archive from *GitHub*

First of all, backup of your `Update.ini` config file.

Then, download the latest version, extract the archive and copy the relevant files into the target directory as described in the [installation instructions](https://github.com/urbanware-org/wideredist/wiki/Installing-WiDeRedist-client#client-side-script-and-config).

Rename the config file of the latest version from `Update.ini` to e.g. `LatestUpdate.ini`. Now, copy your backed up config file into the directory.

Compare the contents of both config files (e.g. to see if there are new options) and if necessary, adjust the settings in your config file so they satisfy your needs. Maybe you do not have to change anything, but that depends on your environment.

When done with the config, manually run the script to see if it works as expected. If so, you can delete the `LatestUpdate.ini` file if you want.

[Top](#)

## Update the client manually using the *WiDeRedist* server

Use your browser and navigate to your *WiDeRedist* server. In the resulting index page you can find the directory `client`. If this directory is missing, the server-side update check feature on the has been disabled.

Inside that directory there are two files that need to be downloaded:

*   `DefenderUpdate.ps1` (the latest version of the client-side script)
*   `UpdateDefault.ini` (a sample config file containing the default values)

Simply replace the local client-side script with the downloaded one.

Copy (or move) the downloaded config file into your local *WiDeRedist* directory. Compare the contents of the local config file `Update.ini` with the downloaded one (e.g. to see if there are new options) and if necessary, adjust the settings in your config file so they satisfy your needs. Maybe you do not have to change anything, but that depends on your environment.

[Top](#)