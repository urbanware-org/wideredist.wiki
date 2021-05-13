# Installing *WiDeRedist* server on *BSD*

:information_source: This guide was written for *FreeBSD* 13 and it uses the *nginx* web server.

**Table of contents**
*   [Permission notice](#permission-notice)
*   [Requirements](#requirements)
*   [Web server](#web-server)
*   [Server-side script and config](#server-side-script-and-config)
*   [Cronjob](#cronjob)

----

## Permission notice

You will need **root** privileges for most installation and configuration steps, so this tutorial assumes that the user is logged in as **root**.

[Top](#)

## Requirements

The project does not have many requirements:

*   Some web server such as *Apache* or *nginx* (latter has been used in development and in this guide).
*   The `rsync` package (should already be pre-installed).
*   The `wget` package (must be installed manually).
*   The *Bash* shell (must be installed manually).

Simply install them using the package manager:

```
pkg install bash nginx rsync wget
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

Next, create the root directory of the web server:

```bash
mkdir -p /usr/local/www/defender
```

### Function test

Create a test file inside the root directory of the web server:

```bash
touch /usr/local/www/defender/test
```

Now you can test if the web server works by opening a browser and navigating to the corresponding URL, for example `http://192.168.2.1:8080`. You should see a typical index page with the heading `Index of /` there and the `test` file listed below.

After that, you can remove the temporary file again:

```bash
rm -f /usr/local/www/defender/test
```

[Top](#)

## Server-side script and config

### Download and extract the archive

First, download the latest *WiDeRedist* version.

Set a variable that contains the version number. For example, to download version 1.4.4 use the following command (without any spaces).

```bash
version="1.4.4"
```

As already mentioned, **root** privileges are required for the installation and configuration, however, it is recommended to download the file as a user without those (if existing). Extracting also does not require **root** privileges.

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

The remaining files from the extracted archive as well as the archive itself are useless and can be deleted again:

```bash
rm -fR wideredist-${version}
```

Switch to the target directory and list its content:

```bash
cd /usr/local/opt/wideredist
ls -l
```

There should be four files:

*   `wideredist.sh` (the server-side script file)
*   `wideredist.conf` (the corresponding config file)
*   `wideredist.conf.default` (the sample config file containing the default values)
*   `wideredist.urls` (the config file containing the download URLs)

The script file should already be executable. If not (for whatever reason), run the following command to set the executable flag:

```bash
chmod +x wideredist.sh
```

### Configuration

Edit the file `wideredist.conf`. Inside that file you can set the directory where the definition files should be downloaded to. This directory is set to `/var/www/html/defender`, which is the path used by *Linux* per default:

```bash
definition_path="/var/www/html/defender"
```

Change it as follows:

```bash
definition_path="/usr/local/www/defender"
```

Adjust the settings in the file so they satisfy your needs (e.g. proxy settings, if required). Maybe you don't have to change anything else, but that depends on your environment.

Save the file and exit.

Now, manually run the script to see if it works as expected:

```bash
./wideredist.sh
```

In case the download fails, check if the settings inside `wideredist.conf` are correct and that the system is able to access the internet.

[Top](#)

## Cronjob

Finally, you may add a cronjob to `/etc/crontab` to automatically download the latest definitions, e.g. each hour:

```bash
# Download and redistribute latest Windows Defender definitions
*/5	*	*	*	*	root	/usr/local/opt/wideredist/wideredist.sh &>/dev/null
```

Nevertheless, it is recommended to run the script manually once in a while as it returns if a newer version is available.

[Top](#)