[hastic-server](https://github.com/hastic/hastic-server/wiki) should be up and running.

- Open Grafana
- Navigate to `Configuration - plugins` tab in grafana 

![image](https://user-images.githubusercontent.com/22073083/52333188-a56f7f80-2a0d-11e9-8109-a0111a416c32.png)
- Select `Hastic` app from the list

![image](https://user-images.githubusercontent.com/22073083/52332870-e0bd7e80-2a0c-11e9-8912-932173a8fa01.png)
- Enter your `Hastic server url` into the input field and click `Enable`

![image](https://user-images.githubusercontent.com/22073083/52333027-3e51cb00-2a0d-11e9-8648-ab9b29069d68.png)

- Create new dashboard in Grafana and add `Hastic graph` panel

![image](https://user-images.githubusercontent.com/22073083/52333109-6b9e7900-2a0d-11e9-9829-e21a742bc025.png)

- Open panel edit mode (click `panel title` menu or press "e" hotkey)
- Navigate to `Metrics` tab. Set metrics. Only one metric supported

Read next: [Analytic Units](https://github.com/hastic/hastic-grafana-app/wiki/Analytic-units)


Please note that hastic-panel doesn't use Grafana`s saving mechanism from v0.2.7, [learn more why](https://github.com/hastic/hastic-grafana-graph-panel/wiki/State-persistence).
