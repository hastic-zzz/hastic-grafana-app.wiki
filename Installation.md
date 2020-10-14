## Prerequisites
- Grafana 5.4+

## On Linux
- Navigate to either: 
  - `<GRAFANA_PATH>/data/plugins` (when installed from tarball or source) 
  - or `/var/lib/grafana/plugins` (when installed from `.deb`/`.rpm` package)

- Download hastic app
```
wget https://github.com/hastic/hastic-grafana-app/releases/download/0.5.0/corpglory-hastic-app-0.5.0.tar.gz
```

- Unpack downloaded files
```
tar -zxvf corpglory-hastic-app-0.5.0.tar.gz
```

- Restart grafana-server
  - For grafana installed via Standalone Linux Binaries:
    - Stop any running instances of grafana-server
    - Start grafana-server by:
      ```$GRAFANA_PATH/bin/grafana-server```
  - For grafana installed via Package Manager:
    - type in ```systemctl restart grafana-server```

## Grafana in Docker
You can install Hastic App to Grafana in Docker passing it as environment variable (as described in [Grafana docs](http://docs.grafana.org/installation/docker/#installing-plugins-from-other-sources))

```bash
docker run \
  -p 3000:3000 \
  -e "GF_INSTALL_PLUGINS=https://github.com/hastic/hastic-grafana-app/releases/download/0.5.0/corpglory-hastic-app-0.5.0.zip;corpglory-hastic-app" \
  grafana/grafana
```