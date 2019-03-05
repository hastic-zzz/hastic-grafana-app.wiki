You can install Hastic App to Grafana in Docker passing it as environment variable (as described in [Grafana docs](http://docs.grafana.org/installation/docker/#installing-plugins-from-other-sources))

```bash
docker run \
  -p 3000:3000 \
  -e "GF_INSTALL_PLUGINS=https://github.com/hastic/hastic-grafana-app/releases/download/0.3.1/corpglory-hastic-app-0.3.1.zip;corpglory-hastic-app" \
  grafana/grafana
```