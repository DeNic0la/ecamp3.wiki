
NameVirtualHost *:80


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



