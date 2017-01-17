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
