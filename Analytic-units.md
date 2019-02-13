There are two types of analytic units: patterns and basic threshold.

## Creating Analytic units
- Navigate to `Analytics tab`

![image](https://user-images.githubusercontent.com/22073083/52715913-ad4f9680-2fae-11e9-80d9-007e0e346010.png)

  - Push `Add Analytic Unit` button

    ![image](https://user-images.githubusercontent.com/22073083/52715963-c6584780-2fae-11e9-98f7-66ce0466a199.png)

  - Set the desired Analytic unit name and Choose a `Detector Type` (pattern/threshold)

    ![image](https://user-images.githubusercontent.com/22073083/52716367-aaa17100-2faf-11e9-9b48-68fe694c6806.png)

  - For `pattern` choose needed pattern type (General, Peaks, Troughs, Jumps, Drops) and press `create`

    ![image](https://user-images.githubusercontent.com/22073083/52716581-1c79ba80-2fb0-11e9-89db-4e7cd37dce0f.png)

  - For `Threshold` just press `create`

*You can create more than 1 Analytic unit. Just repeat the provided steps.*

## Set up Threshold detector
  - Choose a condition from the dropdown menu, type in the needed value in the input box and click `Apply`

    ![image](https://user-images.githubusercontent.com/22073083/52716709-682c6400-2fb0-11e9-821f-fd97463f7d31.png)


## Label your data
  - Click button with chart icon
  - Highlight anomalies on graph holding `Ctrl` button on Windows or `Cmd` on Mac
  - When you have finished labeling - click the button with the chart icon once more. `saving...` status should appear.
- `Learning` status should appear while hastic-server is learning (first learning can take a while).
- When `Learning` status disappears - the patterns should become labeled in your graph
- ![image](https://user-images.githubusercontent.com/22073083/46791885-bbfd1700-cd4a-11e8-8c50-07346914055f.png)
 this icon means that the anomaly was marked by the server
- ![image](https://user-images.githubusercontent.com/22073083/46791921-ca4b3300-cd4a-11e8-8569-f1d698ac7503.png)
 this icon means that the anomaly was marked by the user