# Installation guide for *FreeBSD* 13

## Required packages

First of all, install the required packages:

```
pkg install nginx rsync wget
```

[Top](#)

## Web server configuration

First, edit the main config file `/usr/local/etc/nginx/nginx.conf`. Scoll down to the bottom of the file, which ends with a line containing just single curly bracket (`}`).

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

Save and close the file. Next, create the given web server root directory:

```bash
mkdir -p /usr/local/www/defender
```

Restart the *nginx* web server service

```bash
service nginx restart
```

and make it start automatically on boot:

```bash
sysrc nginx_enable=YES
```

[Top](#)

## Install *WiDeRedist*

If not already existing, create the directory for optionally installed software and go there.

```bash
mkdir -p /usr/local/opt
cd /usr/local/opt/
```

Set a variable that contains the version number. For example, to download version 1.4.4 use the following command (without any spaces).

```bash
version="1.4.4"
```

Then, download the corresponding archive
 
```bash
wget --content-disposition https://github.com/urbanware-org/wideredist/archive/${version}.tar.gz
```

and extract it:

```bash
tar xfv wideredist-${version}.tar.gz
```

Create the target directory and copy the relevant files there:

```bash
mkdir /usr/local/opt/wideredist
cp -f wideredist-${version}/server/* /usr/local/opt/wideredist/
```
You can delete the downloaded file and its extracted contents again if you want:

```bash
rm -fR wideredist-${version}*
```

vim /usr/local/opt/wideredist/wideredist.conf

/usr/local/www/defender

[Top](#)