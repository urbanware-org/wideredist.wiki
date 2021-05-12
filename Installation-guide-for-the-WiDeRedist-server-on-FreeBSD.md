# Installation guide for the *WiDeRedist* server on *FreeBSD*

**Table of contents**
*   [Preliminary remarks](#preliminary-remarks)
*   [Required packages](#required-packages)
*   [Web server](#web-server)
*   [Installation](#installation)
*   [Configuration](#configuration)
*   [Manual execution](#manual-execution)
*   [Cronjob](#cronjob)

----

## Preliminary remarks

Notes before following this guide:

*   You should read (and understand) the [general installation instructions](../Installing-WiDeRedist-server) first.
*   This guide was written for *FreeBSD* 13.
*   It uses the *nginx* web server.

[Top](#)

## Required packages

Some packages need to be installed to make the *WiDeRedist* server work.

```
pkg install nginx rsync wget
```

[Top](#)

## Web server

First, enable the *nginx* web server service:

```bash
sysrc nginx_enable=YES
```

Then, edit the main config file `/usr/local/etc/nginx/nginx.conf`. Scoll down to the bottom of the file, which ends with a line containing just single curly bracket (`}`).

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

[Top](#)

## Installation

### Download and extract the archive

:warning: This step should not be done with a user that has administrative privileges (if existing).

Set a variable that contains the version number. For example, to download version 1.4.4 use the following command (without any spaces).

```bash
version="1.4.4"
```

Next, go to the temporary directory

```bash
cd /tmp/
```

and download the corresponding archive:
 
```bash
wget --content-disposition https://github.com/urbanware-org/wideredist/archive/${version}.tar.gz
```

When the download has finished, extract it:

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

## Configuration

Edit the `/usr/local/opt/wideredist/wideredist.conf` file. You can find the following line there:

```bash
definition_path="/var/www/html/defender"
```

Change it as follows:

```bash
definition_path="/usr/local/www/defender"
```

Save the file and exit.

[Top](#)

## Manual execution

Run the *WiDeRedist* server-side script as follows:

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

[Top](#)
