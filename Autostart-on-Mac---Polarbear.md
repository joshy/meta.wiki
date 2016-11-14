# Overview

![Components](https://github.com/irrwitz/meta/blob/master/docs/Architecture.png)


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

# File contents
org.usb.pacscrawler.plist
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Disabled</key>
    <false/>
    <key>KeepAlive</key>
    <true/>
    <key>RunAtLoad</key>
    <true/>
    <key>Label</key>
    <string>org.usb.pacscrawler</string>
    <key>ProgramArguments</key>
    <array>
      <string>/Users/pacs/anaconda/bin/uwsgi</string>
      <string>--ini</string>
      <string>/Users/pacs/meta/meta.ini</string>
    </array>
    <key>StandardOutPath</key>
    <string>/Users/pacs/meta/launchd.stdout.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/pacs/meta/launchd.stderr.log</string>
</dict>
</plist>
```

org.usb.solr.plist
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>org.usb.solr</string>

    <key>OnDemand</key>
    <false/>

    <key>UserName</key>
    <string>pacs</string>

    <key>GroupName</key>
    <string>admin</string>

    <key>ProgramArguments</key>
    <array>
      <string>/usr/local/bin/solr</string>
      <string>start</string>
    </array>
</dict>
</plist>
```

nginx.plist 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
                       "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
  <key>Label</key><string>nginx</string>
  <key>Program</key><string>/usr/local/bin/nginx</string>
  <key>KeepAlive</key><true/>
  <key>NetworkState</key><true/>
  <key>StandardErrorPath</key><string>/var/log/system.log</string>
  <key>LaunchOnlyOnce</key><true/>
  </dict>
</plist>
```