## On linux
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

## To Grafana in Docker
You can install Hastic App to Grafana in Docker passing it as environment variable (as described in [Grafana docs](http://docs.grafana.org/installation/docker/#installing-plugins-from-other-sources))

```bash
docker run \
  -p 3000:3000 \
  -e "GF_INSTALL_PLUGINS=https://github.com/hastic/hastic-grafana-app/releases/download/0.3.1/corpglory-hastic-app-0.3.1.zip;corpglory-hastic-app" \
  grafana/grafana
```

## From source
**Note, that <GRAFANA_PATH>/data/plugins directory will NOT be present until grafana-server was started at least once!**

**Also possible to create directory manually by typing:**
```
mkdir -p data/plugins
```

- Navigate to `/plugins` directory in `<GRAFANA_PATH>/data`
```
cd $GRAFANA_PATH/data/plugins
```

- Clone the repository
```
git clone https://github.com/hastic/hastic-grafana-app.git
```

- Navigate to /hastic-grafana-app directory
```
cd $GRAFANA_PATH/data/plugins/hastic-grafana-app
```

- Install necessary dependencies
```
npm install
```

- Build hastic grafana app
```
npm run build
```

- Restart grafana-server
  - For grafana installed via Standalone Linux Binaries:
    - Stop any running instances of grafana-server
    - Start grafana-server by:
      ```$GRAFANA_PATH/bin/grafana-server```
  - For grafana installed via Package Manager:
    - type in ```systemctl restart grafana-server```
