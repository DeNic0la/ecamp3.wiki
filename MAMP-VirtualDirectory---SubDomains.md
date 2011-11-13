
#
# Virtual Hosts
#
# If you want to maintain multiple domains/hostnames on your
# machine you can setup VirtualHost containers for them. Most configurations
# use only name-based virtual hosts so the server doesn't need to worry about
# IP addresses. This is indicated by the asterisks in the directives below.
#
# Please see the documentation at 
# <URL:http://httpd.apache.org/docs/2.2/vhosts/>
# for further details before you try to setup virtual hosts.
#
# You may use the command line option '-S' to verify your virtual host
# configuration.

#
# Use name-based virtual hosting.
#
NameVirtualHost *:80

#
# VirtualHost example:
# Almost any Apache directive may go into a VirtualHost container.
# The first VirtualHost section is used for all requests that do not
# match a ServerName or ServerAlias in any <VirtualHost> block.
#
<VirtualHost *:80>
    ServerAdmin forte@musegg.ch
    DocumentRoot "/Users/pirminmattmann/Sites"
    ServerName localhost
</VirtualHost>

<VirtualHost *:80>
    ServerAdmin forte@musegg.ch
    DocumentRoot "/Users/pirminmattmann/Sites/eCamp3/public_api"
    ServerName api.ecamp.dev
    ServerAlias www.api.ecamp.dev
    SetEnv APPLICATION_ENV "development"
    ErrorLog "/Users/pirminmattmann/Sites/eCamp3/data/log/err_api_dev"
    CustomLog "/Users/pirminmattmann/Sites/eCamp3/data/log/log_api_dev" common
</VirtualHost>

<VirtualHost *:80>
    ServerAdmin forte@musegg.ch
    DocumentRoot "/Users/pirminmattmann/Sites/eCamp3/public"
    ServerName ecamp.dev
    ServerAlias www.ecamp.dev
    SetEnv APPLICATION_ENV "development"
    ErrorLog "/Users/pirminmattmann/Sites/eCamp3/data/log/err_dev"
    CustomLog "/Users/pirminmattmann/Sites/eCamp3/data/log/log_dev" common
</VirtualHost>

<VirtualHost *:80>
    ServerAdmin forte@musegg.ch
    DocumentRoot "/Users/pirminmattmann/Sites/eCamp3.2/application/public"
    ServerName ecamp3.dev
    ServerAlias www.ecamp3.dev
    SetEnv APPLICATION_ENV "development"
    ErrorLog "/Users/pirminmattmann/Sites/eCamp3.2/application/data/log/err_dev"
    CustomLog "/Users/pirminmattmann/Sites/eCamp3.2/application/data/log/log_dev" common
</VirtualHost>



