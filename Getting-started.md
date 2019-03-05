[hastic-server](https://github.com/hastic/hastic-server/wiki) should be up and running.

- Open Grafana
- Navigate to `Configuration - Data sources`

![image](https://user-images.githubusercontent.com/22073083/53750634-5c4f0600-3ebb-11e9-9ee0-fd60fd5f640d.png)

- Add `Hastic Datasource`

![image](https://user-images.githubusercontent.com/22073083/53790205-78908880-3f37-11e9-8108-217d38549992.png)

![image](https://user-images.githubusercontent.com/22073083/53790171-5bf45080-3f37-11e9-82b9-7132abd84aa2.png)

  - If you need queries to go to Hastic from the browser: choose `Browser` access type
  - If you need queries to go to Hastic from grafana as a proxy: choose `Server` access type

![image](https://user-images.githubusercontent.com/22073083/53790038-f607c900-3f36-11e9-97fe-8e866bc32f47.png)

- Set up `HASTIC_SERVER_URL` in Hastic Datasource

![image](https://user-images.githubusercontent.com/22073083/53790070-0e77e380-3f37-11e9-893c-d04ff4937e02.png)

- Click `Save and test`. You should see these success messages:

![image](https://user-images.githubusercontent.com/22073083/53790125-44b56300-3f37-11e9-8968-f41c77a1e8ef.png)


- Create new dashboard in Grafana 

![image](https://user-images.githubusercontent.com/22073083/52334325-7575ab80-2a10-11e9-89df-0d8ec9d394b2.png)

- Add `Hastic graph` panel

![image](https://user-images.githubusercontent.com/22073083/52333109-6b9e7900-2a0d-11e9-9829-e21a742bc025.png)

- Open panel edit mode (click `panel title` menu or press "e" hotkey)

![image](https://user-images.githubusercontent.com/22073083/52334395-a2c25980-2a10-11e9-8789-9fb44fc3098b.png)

- Navigate to `Analytics` tab. Choose your prefered Hastic-Datasource

![image](https://user-images.githubusercontent.com/22073083/53790323-bf7e7e00-3f37-11e9-9a96-d442c261ff0e.png)

- In the top-right corner of your panel you shold see this success message:

![image](https://user-images.githubusercontent.com/22073083/53790379-d91fc580-3f37-11e9-8295-c62d17852ca9.png)

- Navigate to `Metrics` tab. Set metrics. Only one metric supported

![image](https://user-images.githubusercontent.com/22073083/52334446-c1c0eb80-2a10-11e9-82ac-89e9d1a0a4d8.png)


Read next: [Analytic Units](https://github.com/hastic/hastic-grafana-app/wiki/Analytic-units)


Please note that Hastic-Grafana-app won't use Grafana`s saving mechanism from v0.3.2(?), [learn more why](https://github.com/hastic/hastic-grafana-graph-panel/wiki/State-persistence).
