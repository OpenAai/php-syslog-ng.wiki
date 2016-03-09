### General
This installation document may miss some details, but will give you the rough lines.

### OS and software
I have only tested this installation with Ubuntu (14.04/16.04) and Debian 8. This is completely based upon a fresh installation of a new server. I prefer to work with virtual machines.

### Installation
Install the necessary software.
####Extra software
`sudo apt-get install apache2 php5 php5-gd php5-cli php5-mysql php5-ldap mysql-server syslog-ng msttcorefonts libtext-levenshteinxs-perl`

The working directory for Apache will be /var/www, so that where the php-syslog-ng software will be placed.

####Web config
`git clone https://github.com/OpenAai/php-syslog-ng.git`

`sudo cp -ra php-syslog-ng/www/* /var/www`

`sudo rm -r /var/www/html/`

`sudo mv php-syslog-ng/www/* /var/www/`

`sudo mkdir /var/www/html/config`

`sudo chown -R www-data:www-data /var/www`

`sudo sed -i -e 's/max_execution_time = 30/max_execution_time = 60/g' /etc/php5/apache2/php.ini`

`sudo sed -i -e 's/display_errors = Off/display_errors = On/g' /etc/php5/apache2/php.ini`

`sudo service apache2 reload`

* * Now start the web installation by going to your newly created website.

####Syslog-ng & log config
`sudo cp /var/www/scripts/contrib/system_configs/syslog-ng.conf /etc/syslog-ng/conf.d/logzilla.conf`

`sudo systemctl restart syslog-ng.service`

`sudo mkdir /var/log/logzilla`

Add the content of the file /var/www/scripts/contrib/system_configs/crontab to the crontab of root

`sudo crontab -e`

Create a file "/etc/logrotate.d/logzilla" with the content

`var/log/logzilla/*.log {`

`  missingok`

`  compress`

`  rotate 5`

`  daily`

`  postrotate`

`  /etc/init.d/syslog-ng restart > /dev/null 2>&1 || true`

`  endscript`

`}`
