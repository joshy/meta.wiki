# Install java
```bash
sudo add-apt-repository ppa:webupd8team/java 
sudo apt-get update
sudo apt-get install oracle-java8-installer
java -version
```

# Install DCMTK 
```bash
sudo apt-get install dcmtk uwsgi uwsgi-plugin3
```

# Install solr 
(taken from https://www.howtoforge.com/tutorial/how-to-install-and-configure-solr-on-ubuntu-1604/)
```
wget http://mirror.easyname.ch/apache/lucene/solr/6.3.0/solr-6.3.0.tgz
tar xzf solr-6.0.1.tgz solr-6.0.1/bin/install_solr_service.sh --strip-components=2
sudo ./install_solr_service.sh solr-6.0.1.tgz
service solr status
```

# Install meta
Location is /var/www/meta
Systemd service is on `/etc/systemd/system/meta.service`

## create a virtualenv for meta 
```
virtualenv --python /usr/bin/python3 /var/www/env
```

## systemd
```meta.service
[Unit]
Description=uWSGI instance to meta aka pacscrawler
After=network.target

[Service]
User=cyriacj
Group=www-data
WorkingDirectory=/var/www/meta
ExecStart=/usr/bin/uwsgi --ini /etc/uwsgi/apps-enabled/meta.ini

[Install]
WantedBy=multi-user.target
```
After that it needs to be installed
```
sudo systemctl start myproject
sudo systemctl enable myproject
```
## uWSGI

uwsgi is running, config file is on `/etc/uwsgi/apps-available` with link to `/etc/uwsgi/apps-enabled`
```meta.ini
[uwsgi]
socket = /var/www/meta/meta.sock
chown-socket = cyriacj:www-data
chmod-socket = 664
cheaper = 2
plugins=python3
module = meta.app:app

master = true
processes = 5
vacuum = true
die-on-term = true
```

## NGINX
Add configuration to nginx `/etc/nginx/sites-available` and link in `/etc/nginx/sites-enabled`
```
server {
    listen 9000;
    server_name 10.5.66.110;
    location / {
        include uwsgi_params;
        uwsgi_pass unix:/var/www/repo/repo.sock;
    }
}

```
