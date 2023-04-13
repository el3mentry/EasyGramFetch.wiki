# Requirements:

This is the phase which you can complete after completing the [Step (1)](https://github.com/rhitabratakarar/EasyGramFetch/wiki/(1)-Initial-Setup) and [Step (2)](https://github.com/rhitabratakarar/EasyGramFetch/wiki/(2)-Domain-Name,-SSL-Certificate).


# Recommended Programs (Optional):

1. A multiplexer program like [tmux](https://github.com/tmux/tmux/wiki) is recommended.

2. With this, you can create two separate panes and keep each of the server running under a single tmux instance.


# Pre-setup:

1. First update and upgrade the system to the latest version.

        $ sudo apt update && apt upgrade

2. Restart the system from the Azure Console if necessary.

3. Install Git:

        $ sudo apt install git

4. Clone the repository inside your `$HOME` directory:

        $ cd $HOME && git clone https://github.com/rhitabratakarar/EasyGramFetch.git

5. Check for the status of `UFW`, and disable (**optional**: Either disable or allow the ports. [Read more.](https://help.ubuntu.com/community/UFW)):

        $ sudo ufw disable && ufw reset
    
    In case you want to allow the ports, allow the following:
        
        a. PORT 1337
        b. PORT 443
        c. PORT 5000


6. Install Tmux:

        $ sudo apt install tmux

7. Restart the system.


# Setting up Apache HTTP Web Server:

1. Install the Apache HTTP Web Server using the command:

        $ sudo apt install apache2

2. You have to upload your SSL Certificate files inside your `$HOME` directory. You can use the File Transfer Protocol to transfer your certificates from local to remote. `sftp` or similar commands might be useful in this scenario.

3. Configure the file (000-default.conf) under `/etc/apache2/sites-enabled` in the following format by filling up the necessities like your servername, your ssl certificates and your newly bought URL (HTTPS Required).

        <VirtualHost *:443>
            # The ServerName directive sets the request scheme, hostname and port that
            # the server uses to identify itself. This is used when creating
            # redirection URLs. In the context of virtual hosts, the ServerName
            # specifies what hostname must appear in the request's Host: header to
            # match this virtual host. For the default virtual host (this file) this
            # value is not decisive as it is used as a last resort host regardless.
            # However, you must set it for any further virtual host explicitly.

            ServerAdmin webmaster@localhost
            DocumentRoot /var/www/html
            ServerName ---------- YOUR DOMAIN NAME GOES HERE ----------

            SSLEngine on
            SSLCertificateFile ---------- YOUR CERTIFICATE (.SRT) FILE PATH ----------
            SSLCertificateKeyFile ---------- YOUR CERTIFICATE (.KEY) FILE PATH ----------

            ProxyPreserveHost On

            ProxyPass / http://localhost:1337/
            ProxyPassReverse / http://localhost:1337/

            SSLCACertificateFile ---------- YOUR INTERMEDIATE.CRT FILE PATH ----------

            # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
            # error, crit, alert, emerg.
            # It is also possible to configure the loglevel for particular
            # modules, e.g.
            #LogLevel info ssl:warn

            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined

            # For most configuration files from conf-available/, which are
            # enabled or disabled at a global level, it is possible to
            # include a line for only one particular virtual host. For example the
            # following line enables the CGI configuration for this host only
            # after it has been globally disabled with "a2disconf".
            #Include conf-available/serve-cgi-bin.conf
        </VirtualHost>

        # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
    
        <VirtualHost *:80>
            ServerName ---------- YOUR DOMAIN NAME ----------
            Redirect permanent / ---------- YOUR URL (HTTPS) ----------
        </VirtualHost>
    
4. Traverse inside your `sites-enabled` directory from the terminal and type all the mentioned commands:

        $ sudo a2ensite 000-default.conf
        $ sudo a2enmod ssl
        $ sudo a2enmod proxy
        $ sudo a2enmod proxy_balancer
        $ sudo a2enmod proxy_http

5. Restart the apache2 webserver and check for the status.

        $ sudo systemctl restart apache2
        $ sudo systemctl status apache2
    
    *Note*: If you see the status of the server has failed, please go through the logs.

6. Install `FFMPEG`:

        $ sudo apt install ffmpeg

7. Install Python3, Pip, and venv:

        $ sudo apt install python3 python3-pip python3-venv

8. Install NodeJS from [here](https://github.com/nodesource/distributions#debinstall). the link will contain the following commands:

        $ curl -fsSL https://deb.nodesource.com/setup_19.x | sudo -E bash -
        $ sudo apt-get install -y nodejs


Reference : [ https://www.digitalocean.com/community/tutorials/how-to-use-apache-http-server-as-reverse-proxy-using-mod_proxy-extension-ubuntu-20-04 ](https://www.digitalocean.com/community/tutorials/how-to-use-apache-http-server-as-reverse-proxy-using-mod_proxy-extension-ubuntu-20-04)


***

# Other useful commands:


* For listening to actively running ports on the VM:
`sudo lsof -i -P -n | grep -i listen`


* For actively watching apache access log file:
`tail -f /var/log/apache2/access.log`


* For seeing the list of files in a directory in human-readable format:
`la -lah`
