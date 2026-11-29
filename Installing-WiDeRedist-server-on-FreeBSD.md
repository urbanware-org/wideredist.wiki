# Installing *WiDeRedist* server on *FreeBSD*

:smiling_imp: This guide was written for *FreeBSD* 13 and it uses the *nginx* web server.

**Table of contents**
*   [Permission notice](#permission-notice)
*   [Requirements](#requirements)
*   [Web server](#web-server)
*   [Server-side script and config](#server-side-script-and-config)
*   [Cronjob](#cronjob)

----

## Permission notice

You will need **superuser privileges** for most installation and configuration steps, so this tutorial assumes that the user is logged in as **root**.

[Top](#)

## Requirements

The project does not have many requirements. Some of them may already be pre-installed.

*   Some web server such as *Apache* or *nginx* (latter has been used in development and in this guide)
*   The *Bash* shell (must be installed, but it does not have to be set as the default one)
*   The following tools or packages:
    *   `curl` or `wget` (latter is used in the installation instructions)
    *   `file` (optional, used to verify the MIME type of the downloaded files)
    *   `rsync`

Simply install them using the package manager:

```
pkg install bash file nginx rsync wget
```

[Top](#)

## Web server

As already mentioned above, you need a web server to provide the downloaded definitions.

### Configuration

First, enable the *nginx* web server service:

```bash
sysrc nginx_enable=YES
```

Then, edit its main config file `/usr/local/etc/nginx/nginx.conf` with the editor of your choice. Scoll down to the bottom of the file, which ends with a line containing just single curly bracket (`}`).

> [!IMPORTANT]
> This is a quick-and-dirty example of configuring the web server, though it is **not recommended** to do it this way.
>
> For details about its recommended, proper and secure configuration, refer to the web server documentation or various how-tos online.

Above that bracket, add the following lines:

```nginx
    server {
        listen 8080;
        root /usr/local/www/defender;
        location / {
            autoindex on;
        }
    }
```

When done, save and close the file and restart the web server service:

```bash
service nginx restart
```

Create the root directory of the web server:

```bash
mkdir -p /usr/local/www/defender
```

### Function test

Create a temporary test file inside the root directory of the web server:

```bash
touch /usr/local/www/defender/test
```

Now you can locally test if the web server works by opening a browser and navigating to `localhost:8080`. You can also test the server from a different system in the same network by navigating to the corresponding URL, for example `http://192.168.2.1:8080`. In both cases you should see a typical index page with the heading `Index of /` there and the `test` file listed below.

After that, you can remove the temporary file again:

```bash
rm -f /usr/local/www/defender/test
```

[Top](#)

## Server-side script and config

### Download and extract the archive

First, get the version number of the [latest release](https://github.com/urbanware-org/wideredist/releases/latest) and set the variable `version` with that value.

For example, if the latest version is **1.5.1** use the following command (without any spaces).

```bash
version="1.5.1"
```

As already mentioned, **superuser privileges** are required for the installation and configuration. However, it is recommended to download the file as a user **without** those (if existing).

Download the *WiDeRedist* version as follows:

```bash
wget --content-disposition https://github.com/urbanware-org/wideredist/archive/${version}.tar.gz
```

Then, extract the downloaded archive file:

```bash
tar xfv wideredist-${version}.tar.gz
```

### Install the server-side components

Create the directory for the *WiDeRedist* server-side script and its configs and move the extracted files there: 

```bash
mkdir -p /usr/local/opt/wideredist
mv wideredist-${version}/server/* /usr/local/opt/wideredist/
```

The remaining files from the extracted archive as well as the archive itself can be deleted again:

```bash
rm -fR wideredist-${version}
```

Switch to the target directory and list its content:

```bash
cd /usr/local/opt/wideredist
ls -l
```

There should be seven files:

*   `wideredist.sh` (the server-side script file)
*   `wideredist.conf` (the corresponding config file)
*   `wideredist.conf.default` (the sample config file containing the default values)
*   `wideredist.urls` (the config file containing the download URLs)
*   `CHANGELOG`, `LICENSE` and `README`

The script file should already be executable. If not (for whatever reason), run the following command to set the executable flag:

```bash
chmod +x wideredist.sh
```

### Configuration

Edit the file `wideredist.conf`. Inside that file you can set the directory where the definition files should be downloaded to. This directory is set to `/var/www/html/defender`, which is the path used by *Linux* per default:

```bash
definition_path="/var/www/html/defender"
```

This must be changed to the following:

```bash
definition_path="/usr/local/www/defender"
```

Adjust the further settings in the file so they satisfy your needs (e.g. proxy settings, if required). Maybe you don't have to change anything else, but that depends on your environment.

Save and close the file.

Now, manually run the script to see if it works as expected:

```bash
./wideredist.sh
```

In case the download fails, check if the settings inside `wideredist.conf` are correct and that the system is able to access the internet.

[Top](#)

## Cronjob

Finally, you may add a cronjob to `/etc/crontab` to automatically download the latest definitions, e.g. every two hours:

```bash
# Download and redistribute latest Microsoft Defender Antivirus definitions
0	*/2	*	*	*	root	/usr/local/opt/wideredist/wideredist.sh &>/dev/null
```

Nevertheless, it is recommended to run the script manually once in a while as it returns if a newer version is available, unless the update check is disabled.

[Top](#)