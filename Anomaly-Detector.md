## Basic Case
Anomaly detection based on confidence bounds
1) Create Ananlytic Unit
![](https://user-images.githubusercontent.com/5675912/58046507-31855d00-7b4e-11e9-94eb-c8b4e0fb3567.png)
2) Choose detector type (Detector Type -> anomaly)
![](https://user-images.githubusercontent.com/5675912/58046548-4bbf3b00-7b4e-11e9-8ef1-d71be97ee62c.png)
3) Click `Create`
![](https://user-images.githubusercontent.com/5675912/58046580-6a253680-7b4e-11e9-8e06-df0ebac0ddc8.png))
4) Enable `Inspect` mode to see HSR (Hastic Signal Representaion) -- data that comes to Hastic server
Note: aggregation resolution (points on one time unit) of data depends on time range which is set when you create analytic unit
![](https://user-images.githubusercontent.com/5675912/58046877-3ac2f980-7b4f-11e9-9bfe-b3b7d095d037.png)
5) Related curves will be shown on the graph: HSR, Upper and Lower bounds (bounds are smoothed HSR plus/minus value of Confidence)
![](https://user-images.githubusercontent.com/5675912/58047009-9f7e5400-7b4f-11e9-8699-94c3a664802d.png)
6) To change bounds of "normal" metric behavior you can change `Confidence` value. Click to field [5], change value (here we change confidence to 20% CPU usage) and click `Save` button [6].
![](https://user-images.githubusercontent.com/5675912/58047076-db191e00-7b4f-11e9-8a34-dfc4c5e97019.png)
7) Bounds are minimized and we got some "anomaly" data
![](https://user-images.githubusercontent.com/5675912/58047113-fc7a0a00-7b4f-11e9-81eb-fd4e4b0ea829.png)
8) Change `Alpha` value [7] to make bounds more or less smoothed and save unit [8]
Note: `Alpha` takes value from 0 to 1
![](https://user-images.githubusercontent.com/5675912/58047154-11569d80-7b50-11e9-8334-034f93c779f6.png)
9) more "alpha" - more sharp bounds
![](https://user-images.githubusercontent.com/5675912/58047257-6b576300-7b50-11e9-93ff-9d5c247c51f7.png)
10) less "alpha" - less sharp bounds
![](https://user-images.githubusercontent.com/5675912/58047358-c426fb80-7b50-11e9-82e7-4aee87b6245b.png)
11) Click `Detect` button to get detections (Hastic will find segments which are out of bounds)
![](https://user-images.githubusercontent.com/5675912/58047829-c89fe400-7b51-11e9-9334-3ee60d771a62.png)

## Seasonal data

1) You might have repeated metric's behavior. For expamle peaks every 24 hours on graph
![](https://user-images.githubusercontent.com/5675912/58048167-c7bb8200-7b52-11e9-9f8a-fcc567a7a6e4.png)
2) For our settings (0.2 Confidenc and 0.3 alpha) this is anomaly
![](https://user-images.githubusercontent.com/5675912/58048196-db66e880-7b52-11e9-974b-2b8f681377e8.png)
3) To label that it is normal behavior click "Seasonality" [1]
![](https://user-images.githubusercontent.com/5675912/58048380-4a444180-7b53-11e9-958d-2f5aaf356c02.png)
4) set season length to 24 hours [2 and 3] and save unit [4]
![](https://user-images.githubusercontent.com/5675912/58048705-db1b1d00-7b53-11e9-8972-71a3f88f2cbe.png)
5) To label which segment of data is repeated click "Label" button [5]
![](https://user-images.githubusercontent.com/5675912/58048764-fd149f80-7b53-11e9-9178-4fe9e4dfc811.png)
6) Label segment via Ctrl+Left Mouse
![](https://user-images.githubusercontent.com/5675912/58048801-19184100-7b54-11e9-9ec6-3e63a382c2e2.png)
7) Click "Detect" button to show bounds with your repeated segment and new detections
![](https://user-images.githubusercontent.com/5675912/58048765-fede6300-7b53-11e9-8234-5dc49295e5b7.png)
8) Segment will repeated every 24h and become non-anomaly
![](https://user-images.githubusercontent.com/5675912/58048900-495fdf80-7b54-11e9-9062-7744b2e29403.png)
![](https://user-images.githubusercontent.com/5675912/58048914-541a7480-7b54-11e9-82ea-debeb0f2b120.png)
9) Also you can label another segment and it will also repeated every 24h
![](https://user-images.githubusercontent.com/5675912/58048997-78765100-7b54-11e9-969c-f93a78aa9547.png)
