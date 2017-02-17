# Restart meta
```
sudo service meta restart
```

# Install location
Installed on `/var/www/meta`

# Download location
Files are downloaded to `/var/www/meta/image_data`

# Restart nginx
```
sudo service nginx restart
```

# Restart solr
```
sudo service solr restart
```

# Restart repo (Report server)
```
sudo service repo restart
```

# View logs
sudo journalctl -u meta | less