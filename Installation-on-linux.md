- Navigate to either: 
  - `<GRAFANA_PATH>/data/plugins` (when installed from tarball or source) 
  - or `/var/lib/grafana/plugins` (when installed from `.deb`/`.rpm` package)

- Download hastic graph panel
```
wget https://github.com/hastic/hastic-grafana-app/releases/download/0.3.1/corpglory-hastic-app-0.3.1.tar.gz
```

- Unpack downloaded files
```
tar -zxvf corpglory-hastic-app-0.3.1.tar.gz
```

- Restart grafana-server
  - For grafana installed via Standalone Linux Binaries:
    - Stop any running instances of grafana-server
    - Start grafana-server by:
      ```$GRAFANA_PATH/bin/grafana-server```
  - For grafana installed via Package Manager:
    - type in ```systemctl restart grafana-server```