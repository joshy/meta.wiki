# Configuration
The following files where created to enable autostart on polarbear
```
nginx.plist
org.usb.solr.plist
org.usb.pacscrawler.plist
```

which can be found in `/System/Library/LaunchDaemons`

# Manual
To launch by hand run
```
launchctl load org.usb.solr.plist
```
and to stop use
```
launchctl unload org.usb.solr.plist
```