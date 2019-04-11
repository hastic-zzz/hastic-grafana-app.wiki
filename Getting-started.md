- [Install](https://github.com/hastic/hastic-grafana-app/wiki/Installation) `hastic-grafana-app`

**[hastic-server](https://github.com/hastic/hastic-server/wiki) should be up and running in order for hastic-grafana-app to work properly.**

- Open Grafana
- Navigate to `Configuration - Plugins`
- Find `Hastic` app

![image](https://user-images.githubusercontent.com/1989898/54033652-f7025a00-41c5-11e9-9ccf-345c113c6f80.png)

- `Enable` it

![image](https://user-images.githubusercontent.com/1989898/54033699-10a3a180-41c6-11e9-9f9f-447f2f3c9e85.png)

## Hastic datasource
- Navigate to `Configuration - Data sources`

![image](https://user-images.githubusercontent.com/22073083/53750634-5c4f0600-3ebb-11e9-9ee0-fd60fd5f640d.png)

- Create `Hastic Datasource`

![image](https://user-images.githubusercontent.com/1989898/53804014-6cb4be80-3f57-11e9-9b33-9e80dc6ab44d.png)

- Set up Hastic server URL in Hastic Datasource
  - If you need Hastic to get queried directly from the browser:
choose `Browser` access type
  - If you need Hastic to get queried through Grafana as a proxy (e.g. when your Grafana instance is used with https):
choose `Server` access type

![image](https://user-images.githubusercontent.com/1989898/53804036-7dfdcb00-3f57-11e9-9ed8-21dda36c86b9.png)

- Create new dashboard in Grafana 

![image](https://user-images.githubusercontent.com/22073083/52334325-7575ab80-2a10-11e9-89df-0d8ec9d394b2.png)

- Add `Hastic graph` panel

![image](https://user-images.githubusercontent.com/22073083/52333109-6b9e7900-2a0d-11e9-9829-e21a742bc025.png)

- Open panel edit mode (click `panel title` menu or press "e" hotkey)

![image](https://user-images.githubusercontent.com/22073083/52334395-a2c25980-2a10-11e9-8789-9fb44fc3098b.png)

- Navigate to `Analytics` tab. Choose your preferred Hastic-Datasource

![image](https://user-images.githubusercontent.com/1989898/53812142-ec4c8880-3f6b-11e9-8e9b-66eccf6db09b.png)

- Navigate to `Metrics` tab. Set metrics. Only one metric supported

![image](https://user-images.githubusercontent.com/22073083/52334446-c1c0eb80-2a10-11e9-82ac-89e9d1a0a4d8.png)


Read next: [Analytic Units](https://github.com/hastic/hastic-grafana-app/wiki/Analytic-units)


Please note that Hastic-Grafana-app won't use Grafana`s saving mechanism from v0.3.2, [learn more why](https://github.com/hastic/hastic-grafana-graph-panel/wiki/State-persistence).
