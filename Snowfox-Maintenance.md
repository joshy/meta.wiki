# Restart meta
```
sudo service meta restart
```

#Install location
Installed on `/var/www/meta`

# Download location
Files are downloaded to `/var/www/meta/image_data`

# View logs
sudo journalctl -u meta | less

# Restart nginx
```
sudo service nginx restart
```

# Restart solr
```
sudo service solr restart
```