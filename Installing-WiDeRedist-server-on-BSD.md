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

You will need **root** privileges for most installation and configuration steps.

However, this tutorial assumes that the user is logged in as **root**, which is why `sudo` is omitted here.

[Top](#)

## Requirements

The project does not have many requirements:

*   Some web server such as *Apache* or *nginx* (latter has been used in development and in this guide).
*   The `rsync` package (should already be pre-installed, depending on the distribution).
*   The `wget` package (should already be pre-installed, also depending on the distribution).
*   The *Bash* shell (is not already pre-installed).

Simply install them using the `pkg` package manager:

```
pkg install nginx rsync wget
```

[Top](#)

## Web server

### Configuration

First, enable the *nginx* web server service:

```bash
sysrc nginx_enable=YES
```

Then, edit its main config file `/usr/local/etc/nginx/nginx.conf`. Scoll down to the bottom of the file, which ends with a line containing just single curly bracket (`}`).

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

Save and close the file. Next, create the given web server root directory

```bash
mkdir -p /usr/local/www/defender
```

and restart the web server service:

```bash
service nginx restart
```

### Test file

Create a test file inside the root directory of the webserver:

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

As already mentioned, **root** privileges are required for the installation and configuration, however, it is recommended to download the file as a user without those (if existing).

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

### Configuration

Edit the `/usr/local/opt/wideredist/wideredist.conf` file. You can find the following line there:

```bash
definition_path="/var/www/html/defender"
```

Change it as follows:

```bash
definition_path="/usr/local/www/defender"
```

Save the file and exit.

### Function test

After finishing the configuration steps, run the *WiDeRedist* server-side script as follows:

```bash
/usr/local/opt/wideredist/wideredist.sh
```

[Top](#)

## Cronjob

Finally, you may add a cronjob to `/etc/crontab` to automatically download the latest definitions, e.g. each hour:

```bash
# Download and redistribute latest Windows Defender definitions
*/5	*	*	*	*	root	/usr/local/opt/wideredist/wideredist.sh &>/dev/null
```

Nevertheless, it is recommended to run the script manually once in a while as it returns if a newer version is available.

[Top](#)