Welcome to the HHSC wiki!

[Weather station]

We currently run weewx 3.6.0 on a Raspberry Pi with Raspbian Jessie Lite.

To build a new install:

1. Install Jessie Lite on an SD Card

2. Install the following debian modules
sudo apt-get update
sudo apt-get install php5-fpm php5-memcached php5 rsync memcached python-memcache lighttpd

3. Configure lighttpd to work with PHP and FPM, see
https://www.howtoforge.com/tutorial/install-lighttpd-with-php-fpm-and-mysql-on-debian/

4. Download and install Weewx v 3.6.0 for Debian, see http://www.weewx.com/docs/debian.htm

http://www.weewx.com/docs/debian.htm
sudo dpkg -i weewx_X.Y.Z-R_all.deb
sudo apt-get -f install

5. Download and install the following files from the weewx/user folder in this repository

weewx.conf => /etc/weewx/weewx.conf
livefeed.py => /usr/share/weewx/user/livefeed.py
skin.conf => /etc/weewx/skins/Standard/skin.conf
data.xml.tmpl => /etc/weewx/skins/Standard/data.xml.tmpl
weewx.service => /lib/systemd/system/weewx.service

