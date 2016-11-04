# Configuration
The following files where created to enable autostart on polarbear
```
org.usb.solr.plist
org.usb.pacscrawler.plist
```

which can be found in `/System/Library/LaunchAgent`

# Manual
To launch by hand run
```
launchctl load org.usb.solr.plist
```