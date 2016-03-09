### General
This installation document may miss some details, but will give you the rough lines.

### OS and software
I have only tested this installation with Ubuntu (14.04/16.04) and Debian 8. This is completely based upon a fresh installation of a new server. I prefer to work with virtual machines.

### Installation
Install the necessary software.

`sudo apt-get install apache2 php5 php5-gd php5-cli php5-mysql php5-ldap mysql-server syslog-ng msttcorefonts libtext-levenshteinxs-perl`

The working directory for Apache will be /var/www, so that where the php-syslog-ng software will be placed.

`git clone https://github.com/OpenAai/php-syslog-ng.git`

`sudo cp -ra php-syslog-ng/www/* /var/www`
