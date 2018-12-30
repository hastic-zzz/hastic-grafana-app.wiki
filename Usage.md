[hastic-server](https://github.com/hastic/hastic-server/wiki) should be running in order to use anomaly detection.

- Open new dasboard where you want to see Hastic panel
- Open Dashboard `Settings` (top right corner) and then navigate to `Variables` 
- Add new [variable](http://docs.grafana.org/reference/templating/#variable-types) 
  - set `type` to `Constant`
  - set `name` to `HASTIC_SERVER_URL` 
  - set `value` to URL of your hastic-server instance in your dashboard (e.g. `http://localhost:8000`)
- Save settings and close Settings window
- Open panel edit mode (click `panel title`menu or press "e" hotkey)
- Navigate to `Metrics` tab. Set metrics. Only one metric supported

Read next: [Analytic Units](https://github.com/hastic/hastic-grafana-app/wiki/Analytic-units)


Please note that hastic-panel doesn't use Grafana`s saving mechanism from v0.2.7, [learn more why](https://github.com/hastic/hastic-grafana-graph-panel/wiki/State-persistence).
