# Updating *WiDeRedist* server on *Linux*

**Table of contents**
*   [Permission notice](#permission-notice)
*   [Check for updates](#check-for-updates)
*   [Update the server manually](#update-the-server-manually)
*   [Update the server automatically](#update-the-server-automatically)

----

## Permission notice

You will need **superuser privileges** for the installation and configuration steps.

In the installation steps, `sudo` is being used to execute certain commands which can be omitted in case you already are logged in as **root**.

[Top](#)

## Check for updates

When running *WiDeRedist*, it automatically checks for an update before the script finishes. In case there is one available, it will show a notice. So, it is recommended to run either the server or client-side script manually once in a while.

The new version number will be written into the file `version.dat` on the web server, which is being read by the client-side script which also shows a notice if a newer version is available. So, no matter which of the scripts you start manually, you can see if there is an update. Otherwise there is no update related output at all.

### Disable update check

You can disable the update check, which is not recommended. In order to do this, edit the `wideredist.conf` config file and set the value of `wideredist_update_check` from `1` to `0`.

```bash
wideredist_update_check=0
```

When running the server-side script the next time, the `version.dat` file will be deleted so the client-side script will (and can) not return any update information either.

[Top](#)

## Update the server manually

First of all, backup your config file:

```bash
cd /opt/wideredist
sudo mv wideredist.conf wideredist.conf.backup
```

Then, download the latest version, extract the archive and copy the relevant files into the target directory as described in the [installation instructions](https://github.com/urbanware-org/wideredist/wiki/Installing-WiDeRedist-server-on-Linux#server-side-script-and-config).

After that you have restore your previously backed up config.

```bash
sudo mv -f wideredist.conf.backup wideredist.conf
```

You may compare the default config file from the latest version with yours (e.g. to see if there are new options) which can be done using the following command:

```bash
diff wideredist.conf.default wideredist.conf | grep '='
```

It returns the differences of the two files. The output looks something like this:

```bash
< verify_size=100
> verify_size=40
< proxy_address=""
> proxy_address="192.168.2.100:8080"
```

All lines starting with `<` refer to the default config file, the others starting with `>` to yours. So, the output above shows that the default size verification value has been changed from `100` to `40` in your config and that you have set a proxy server address. In case the command does not return anything the default config file and yours are identical.

If necessary, edit your config file and adjust the settings so they satisfy your needs. Maybe you do not have to change anything, but that depends on your environment.

When done with the config, manually run the script as follows to see if it works as expected:

```bash
sudo ./wideredist.sh
```

[Top](#)

## Update the server automatically

The *WiDeRedist* tool can also be updated automatically. This will only affect the script file, so your config file will be kept untainted.

Notice that even though it worked so far in the past, the feature is used at own risk.

### Enable automatic updates

First, edit the `wideredist.conf` config file and set the value of `wideredist_update_check` from `0` to `1`.

```bash
wideredist_update_check=1
```

Same with `wideredist_update`.

```bash
wideredist_update=1
```

You then should run the script manually and check its output. In case an update is available, *WiDeRedist* downloads it and shows a notice that it will be automatically updated on the next run.

In case an update has been installed, you can see the directory `client` on you web server, which contains the latest version of the client-side script.

[Top](#)

### Compare config files

As mentioned above, the automatic update only affects the script file and your config file will be kept untainted. The new config file will be stored as `wideredist.conf.new`.

You may compare the new config file with yours (e.g. to see if there are new options) which can be done using the following command:

```bash
diff wideredist.conf.new wideredist.conf | grep '='
```

It returns the differences of the two files. The output looks something like this:

```bash
< verify_size=200
> verify_size=100
< proxy_address=""
> proxy_address="192.168.2.100:8080"
```

All lines starting with `<` refer to the default config file, the others starting with `>` to yours. So, the output above shows that the default size verification value has been changed from `100` to `40` in your config and that you have set a proxy server address. In case the command does not return anything the default config file and yours are identical.

If necessary, edit your config file and adjust the settings so they satisfy your needs. Maybe you don't have to change anything, but that depends on your environment.

When done with the config, manually run the script as follows to see if it works as expected:

```bash
sudo ./wideredist.sh
```

[Top](#)