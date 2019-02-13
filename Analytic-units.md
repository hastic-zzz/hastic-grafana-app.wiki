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

  - To delete any Analytic Unit press the  ![image](https://user-images.githubusercontent.com/22073083/52721324-7b443180-2fba-11e9-83cd-2e998070a5aa.png) (delete) button 

*You can create more than 1 Analytic unit. Just repeat the provided steps.*

## Set up Threshold detector
  - Choose a condition from the dropdown menu, type in the needed value in the input box and click `Apply`

    ![image](https://user-images.githubusercontent.com/22073083/52716709-682c6400-2fb0-11e9-821f-fd97463f7d31.png)


## Labeling your data
  - Click the button with the ![image](https://user-images.githubusercontent.com/22073083/52721912-b4c96c80-2fbb-11e9-8c88-bbf9a7f510fe.png) (chart) icon
  - Hold down `Ctrl` button on Windows or `Cmd` on Mac and drag the cursor while holding down `left mouse button` to label patterns on your data.

    ![Labeling in progress](https://user-images.githubusercontent.com/22073083/52722142-18539a00-2fbc-11e9-920d-478775aff442.png)
    ![one labeled segment](https://user-images.githubusercontent.com/22073083/52722218-433dee00-2fbc-11e9-923b-755c6218c8dc.png)

  - When you have finished labeling - click the button with the chart icon once more. `Pending` status should appear.
- The patterns should become labeled in your graph soon
    ![image](https://user-images.githubusercontent.com/22073083/52722561-ee4ea780-2fbc-11e9-94c6-07cbb5dcf53f.png)

    - Segments labeled with chosen color and with thick black borders - are labeled by the user.
    - Segments without thick black border are detected by Hastic.

    - ![image](https://user-images.githubusercontent.com/22073083/46791885-bbfd1700-cd4a-11e8-8c50-07346914055f.png)
 this icon means that the anomaly was marked by the server
    - ![image](https://user-images.githubusercontent.com/22073083/46791921-ca4b3300-cd4a-11e8-8569-f1d698ac7503.png)
 this icon means that the anomaly was marked by the user

- To `unlabel` or `delete` specific segments from the graph you need to:
    - Enter `labeling` mode (described above)
    - Pressing the `D` key twice on your keyboard will enable ![image](https://user-images.githubusercontent.com/22073083/52722880-8a78ae80-2fbd-11e9-92bd-8cdef75a1e0a.png) (deleting) mode
    

    - Hold down `Ctrl` button on Windows or `Cmd` on Mac and drag the cursor while holding down `left mouse button` to label patterns for deletion.
    - Click the button with the ![image](https://user-images.githubusercontent.com/22073083/52721912-b4c96c80-2fbb-11e9-8c88-bbf9a7f510fe.png) (chart) icon to apply changes and exit labeling/deletion mode.