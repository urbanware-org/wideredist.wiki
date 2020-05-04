# Installing the *WiDeRedist* server

**Table of contents**
*   [Requirements](#requirements)
*   [Server installation](#server-installation)

----

## Requirements

The project does not have many requirements.

*   ***Linux*** or ***BSD***:
    *   Some web server such as *Apache* or *nginx* (latter has been used in development).
    *   The `rsync` package (maybe already pre-installed, depending on the distribution).
    *   The `wget` package (same here).
    *   The *Bash* shell (default in most distributions).

[Top](#)

## Server installation

First, the steps which are required on a *Linux* or *BSD* machine.

### Web server

As already mentioned above, you need a web server to provide the downloaded definitions.

Please do not ask me about the base configuration of a web server, as there are plenty how-tos online.

Below is a sample site config file for *nginx* listening on port 8080 using `/var/www/html/defender` as document root.

```nginx
server {
    listen 8080;
    root /var/www/html/defender;
    location / {
        autoindex on;
    }
}
```

When finished, create the corresponding directory

```bash
mkdir -p /var/www/html/defender
```

with the temporary file called `test` inside it:

```bash
touch /var/www/html/defender/test
```

Now you can test if the web server works by restarting its service, opening a browser and navigating to the corresponding URL, for example `http://192.168.2.1:8080`. You should see a typical index page with the heading `Index of /` there and the `test` file listed below.

After that, you can remove the temporary file again:

```bash
rm -f /var/www/html/defender/test
```

### *WiDeRedist* script and config

As **root**, create the directory `/opt/wideredist` and copy the `wideredist.sh` script as well as the config files `wideredist.conf` and `wideredist.conf.default` there.

The script should already be executable. If not (for whatever reason), run the following command to set the executable flag:

```bash
chmod +x /opt/wideredist/wideredist.sh
```

Inside the `wideredist.conf` file you can also set the directory where the definition files should be downloaded to and proxy settings (if required). Notice that if you change the definition path inside the config file, you also have to apply that change to your web server config.

Manually run the script as follows to see if it works as expected:

```bash
/opt/wideredist/wideredist.sh
```

In case the download fails, check if the settings inside `wideredist.conf` are correct and that the system is able to access the internet.

### Cronjob

Finally, you may add a cronjob to `/etc/crontab` to automatically download the latest definitions, e.g. each hour:

```bash
# Download and redistribute latest Windows Defender definitions
0 * * * * root /opt/wideredist/wideredist.sh &>/dev/null
```

Nevertheless, it is recommended to run the script manually once in a while as it returns if a newer version is available.

[Top](#)