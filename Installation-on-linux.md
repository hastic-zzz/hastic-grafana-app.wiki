- Navigate to /plugins directory in either: 
  - `<GRAFANA_PATH>/data` (when installed from tarball or source) 
  - or `/var/lib/grafana` (when installed from `.deb`/`.rpm` package)

- Download hastic graph panel
```
wget https://github.com/hastic/hastic-grafana-graph-panel/releases/download/0.2.7/hastic-graph-panel-0.2.7.tar.gz
```

- Unpack downloaded files
```
tar -zxvf hastic-graph-panel-0.2.7.tar.gz
```

- Restart grafana-server
  - For grafana installed via Standalone Linux Binaries:
    - Stop any running instances of grafana-server
    - Start grafana-server by:
      ```$GRAFANA_PATH/bin/grafana-server```
  - For grafana installed via Package Manager:
    - type in ```systemctl restart grafana-server```