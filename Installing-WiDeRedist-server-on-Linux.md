# Installing *WiDeRedist* server on *Linux*

**Table of contents**
*   [Permission notice](#permission-notice)
*   [Requirements](#requirements)
*   [Web server](#web-server)
*   [Server-side script and config](#server-side-script-and-config)
*   [Cronjob](#cronjob)

----

## Permission notice

You will need **superuser privileges** for most installation and configuration steps.

In the installation steps, `sudo` is being used to execute certain commands which can be omitted in case you already are logged in as **root**.

[Top](#)

## Requirements

The project does not have many requirements. Some of them may already be pre-installed, depending on the distribution.

*   Some web server such as *Apache* or *nginx* (latter has been used in development and in this guide)
*   The *Bash* shell (default in most *Linux* distributions)
*   The following tools or packages:
    *   `curl` or `wget` (latter is used in the installation instructions)
    *   `file` (optional, used to verify the MIME type of the downloaded files)
    *   `rsync`

### Installation

Simply install the packages mentioned above using the corresponding package manager of your distribution.

Some examples can be found below.

#### *Debian* and derivates (e.g. *Ubuntu* and *Linux Mint*)

You can either go with `apt`

```bash
sudo apt install bash file nginx rsync wget
```

or the old-fashioned way using `apt-get`:

```bash
sudo apt-get install bash file nginx rsync wget
```

#### *Red Hat* derivates (e.g. *RHEL*, *CentOS* and *Fedora*)

You can either go with `dnf`

```bash
sudo dnf install bash file nginx rsync wget
```

or the old-fashioned way using `yum` (predecessor of `dnf`):

```bash
sudo yum install bash file nginx rsync wget
```

#### *SuSE Linux* derivates (e.g. *SLES* and *openSUSE*)

Install the packages using `zypper`:

```
sudo zypper install bash file nginx rsync wget
```

[Top](#)

## Web server

As already mentioned above, you need a web server to provide the downloaded definitions.

> [!IMPORTANT]
> This is a quick-and-dirty example of configuring the web server, though it is **not recommended** to do it this way.
>
> For details about its recommended, proper and secure configuration, refer to the web server documentation or various how-tos online.

> [!NOTE]
> Depending on the distribution, the paths and commands for configuring and controlling the services may differ.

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

When finished, restart the web server (usually via `systemctl` command):

```bash
sudo systemctl restart nginx
```

Then, create the corresponding directory

```bash
sudo mkdir -p /var/www/html/defender
```

with the temporary file called `test` inside it:

```bash
sudo touch /var/www/html/defender/test
```

Now you can locally test if the web server works by opening a browser and navigating to `localhost:8080`. You can also test the server from a different system in the same network by navigating to the corresponding URL, for example `http://192.168.2.1:8080`. In both cases you should see a typical index page with the heading `Index of /` there and the `test` file listed below.

After that, you can remove the temporary file again:

```bash
sudo rm -f /var/www/html/defender/test
```

[Top](#)

## Server-side script and config

First, get the version number of the [latest release](https://github.com/urbanware-org/wideredist/releases/latest) and set the variable `version` with that value.

For example, if the latest version is **1.5.1** use the following command (without any spaces).

```bash
version="1.5.1"
```

As already mentioned, **superuser privileges** are required for the installation and configuration. However, it is recommended to download the file as a user **without** those (if existing). For this reason there is no `sudo` before the `wget` command. Extracting also does not require superuser privileges.

Download the *WiDeRedist* version as follows:

```bash
wget --content-disposition https://github.com/urbanware-org/wideredist/archive/${version}.tar.gz
```

Then, extract the downloaded archive file:

```bash
tar xfv wideredist-${version}.tar.gz
```

Create the target directory and move the relevant files there:

```bash
sudo mkdir /opt/wideredist
sudo mv wideredist-${version}/server/* /opt/wideredist/
```

The remaining files from the extracted archive as well as the archive itself can be deleted again:

```bash
sudo rm -fR wideredist-${version}*
````

Switch to the target directory and list its content:

```bash
cd /opt/wideredist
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
sudo chmod +x wideredist.sh
```

Inside the `wideredist.conf` file you can set the directory where the definition files should be downloaded to and proxy settings (if required). You can simply edit the file with the editor of your choice (e.g. ```nano``` or ```vim```) and adjust the settings so they satisfy your needs. Maybe you don't have to change anything, but that depends on your environment.

Notice that if you change the definition path inside the config file, you also have to apply that change to your web server config.

When done with the config, manually run the script as follows to see if it works as expected:

```bash
sudo ./wideredist.sh
```

In case the download fails, check if the settings inside `wideredist.conf` are correct and that the system is able to access the internet.

[Top](#)

## Cronjob

Finally, you may add a cronjob to `/etc/crontab` to automatically download the latest definitions, e.g. every two hours:

```bash
# Download and redistribute latest Windows Defender definitions
0 */2 * * * root /opt/wideredist/wideredist.sh &>/dev/null
```

Nevertheless, it is recommended to run the script manually once in a while as it returns if a newer version is available, unless the update check is disabled.

[Top](#)