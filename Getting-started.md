[hastic-server](https://github.com/hastic/hastic-server/wiki) should be up and running.

- Open Grafana
- Navigate to `Configuration - plugins` tab in grafana 

![image](https://user-images.githubusercontent.com/22073083/52333188-a56f7f80-2a0d-11e9-8109-a0111a416c32.png)
- Select `Hastic` app from the list

![image](https://user-images.githubusercontent.com/22073083/52332870-e0bd7e80-2a0c-11e9-8912-932173a8fa01.png)
- Enter your `Hastic server url` into the input field and click `Enable`

![image](https://user-images.githubusercontent.com/22073083/52333027-3e51cb00-2a0d-11e9-8648-ab9b29069d68.png)

- Create new dashboard in Grafana 

![image](https://user-images.githubusercontent.com/22073083/52334325-7575ab80-2a10-11e9-89df-0d8ec9d394b2.png)

- Add `Hastic graph` panel

![image](https://user-images.githubusercontent.com/22073083/52333109-6b9e7900-2a0d-11e9-9829-e21a742bc025.png)

- Open panel edit mode (click `panel title` menu or press "e" hotkey)

![image](https://user-images.githubusercontent.com/22073083/52334395-a2c25980-2a10-11e9-8789-9fb44fc3098b.png)

- Navigate to `Metrics` tab. Set metrics. Only one metric supported

![image](https://user-images.githubusercontent.com/22073083/52334446-c1c0eb80-2a10-11e9-82ac-89e9d1a0a4d8.png)


Read next: [Analytic Units](https://github.com/hastic/hastic-grafana-app/wiki/Analytic-units)


Please note that hastic-panel won't use Grafana`s saving mechanism from v0.3.0(?), [learn more why](https://github.com/hastic/hastic-grafana-graph-panel/wiki/State-persistence).
