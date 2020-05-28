# Updating *WiDeRedist* server

**Table of contents**
*   [Check for updates](#check-for-updates)
*   [Update *WiDeRedist* manually](#update-wideredist-manually)
*   [Update *WiDeRedist* automatically](#update-wideredist-automatically)

----

## Check for updates

When running *WiDeRedist*, it automatically checks for an update before the script finishes. In case there is one available, it will show a notice. So, it is recommended to run either the server or client side script manually once in a while.

The new version number will be written into the file `version.dat` on the web server, which is being read by the client side script which also shows a notice if a newer version is available. So, no matter which of the script you start manually, you can see if there is an update. Otherwise there is no update related output at all.

[Top](#)

## Update *WiDeRedist* manually

First of all, create a backup of your config or rename it.

```bash
cd /opt/wideredist
mv wideredist.conf wideredist.conf.backup
```

Copy the files from the newer version

*   `wideredist.sh`
*   `wideredist.conf`
*   `wideredist.conf.default`

into the directory `/opt/wideredist`. After that you have restore your previously backed up config.

```bash
mv wideredist.conf.backup wideredist.conf
```

You may take a look inside the file `wideredist.conf.default`, which is contains the default config values (as the name suggests). Its contents should be compared with your config file, if there are new options you want to apply to your config.

[Top](#)

## Update *WiDeRedist* automatically

The *WiDeRedist* tool can be updated automatically. Even though it worked so far in the past, feature is still experimental and thus used at own risk. Notice that this will only affect the script file, so the config file will be kept untainted. The new config file will be stored as `wideredist.conf.new`.

### Enable automatic updates

Simply edit the `wideredist.conf` config file and set the value of `wideredist_update` from `0` to `1`.

```bash
wideredist_update=1
```

You should run the script manually and check its output. In case an update is available, *WiDeRedist* downloads it and shows a notice that it will be automatically updated on the next run.

In case an update has been installed, you can see the directory `client` on you web server, which contains the latest version of the client side script.

[Top](#)