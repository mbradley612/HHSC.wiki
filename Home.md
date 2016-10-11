Welcome to the HHSC wiki!

# Weather station

We currently run weewx 3.6.0 on a Raspberry Pi with Raspbian Jessie Lite.

To build a new install:

1. Install Jessie Lite on an SD Card

2. Install the following debian modules

    sudo apt-get update
    sudo apt-get install php5-fpm php5-memcached php5 rsync memcached python-memcache lighttpd

3. Configure lighttpd to work with PHP and FPM, see
https://www.howtoforge.com/tutorial/install-lighttpd-with-php-fpm-and-mysql-on-debian/#-configuring-lighttpd-and-php

4. Download and install Weewx v 3.6.0 for Debian, see http://www.weewx.com/docs/debian.htm

    sudo dpkg -i weewx_X.Y.Z-R_all.deb
    sudo apt-get -f install

5. Download and install the following files from the weewx/user folder in this repository

weewx.conf => /etc/weewx/weewx.conf  
This contains the configuration file for weewx. The configuration is set to connect to the Vantage Davies weather station on /dev/ttyUSB0. If you want to test, change the [Station]/station_type to Simulator.
You will also need to set the server and user parameters in the [[RSYNC]] section. These have been removed from this file for security purposes.
The [MemcacheJson] section is used by livefeed.py (see below) to define the Memcache server to connect to and the data to write. The user.livefeed.MemcacheJson service is added to the list of services to run as part of the main process in the [[Services]] section at the end of the configuration file.

livefeed.py => /usr/share/weewx/user/livefeed.py  
This is the user extension that takes the live feed from the weather station, converts it into Json and writes it to the Memcache server.
  
skin.conf => /etc/weewx/skins/Standard/skin.conf  
This is a skin configuration file that knows about the data.xml file. 

data.xml.tmpl => /etc/weewx/skins/Standard/data.xml.tmpl  
This is the template for the data.xml file is used by the WordPress website to provide the 5 minute report.

weewx.service => /lib/systemd/system/weewx.service  
This is the systemd unit service file that describes how to start and stop the weewx service. We need to define our own systemd service because it is critical that weewx starts *after* memcached because otherwise weewx fails to connect to the memcache server.

current_weather.php => /var/www/html/current_weather.php
This is the php file that connects to the memcached server and returns the most recent json document that has been stored with key current_weather. The key should match the key defined in the [MemcacheJson] section of weewx.conf

6. Configure passwordless ssh to the web server

We use a background rsync process to push files to the web server. For this to work, you must append the rsa_id.pub of the user that the weewx process runs as (root on the standard weewx debian distro) to the ~/.ssh/authorized_keys file of the ssh login on the web server.

https://www.debian.org/devel/passwordlessssh provides a terse but accurate description of how to do this. https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md is a very nice description, where the Raspberry Pi is the *server*, not the client.

7. Configure the time zone of the Raspberry Pi

    sudo dpkg-reconfigure tzdata

And choose London. This will mean that the time in the live feed will change with summer time. It's probably possible to output the date and time set to be UTC, but we're not doing that at present.