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

    
    ![labelin in progress](https://user-images.githubusercontent.com/22073083/52726470-4d63ea80-2fc4-11e9-8daf-e91a2b2c105f.png)

    ![one labeled segment](https://user-images.githubusercontent.com/22073083/52726537-6bc9e600-2fc4-11e9-8fff-1685d0b66918.png)

  - When you have finished labeling - click the button with the chart icon once more. 
    - ![image](https://user-images.githubusercontent.com/22073083/52725859-0cb7a180-2fc3-11e9-99f7-bba9ab9ba317.png) (Pending) status indicates that Hastic is downloading the dataset.
    - ![image](https://user-images.githubusercontent.com/22073083/52726112-8ea7ca80-2fc3-11e9-9c0c-5940ea7ca581.png) (Learning) status indicates that Hastic is learning and detecting based on labeled segments
- The patterns should become labeled in your graph soon
    ![image](https://user-images.githubusercontent.com/22073083/52726660-a9c70a00-2fc4-11e9-844b-d3ad88301e39.png)


    - Segments labeled with chosen color and with thick black borders - are labeled by the user.
    - Segments without thick black border are detected by Hastic.

    - ![image](https://user-images.githubusercontent.com/22073083/46791885-bbfd1700-cd4a-11e8-8c50-07346914055f.png)
 this icon means that the anomaly was marked by the server
    - ![image](https://user-images.githubusercontent.com/22073083/46791921-ca4b3300-cd4a-11e8-8569-f1d698ac7503.png)
 this icon means that the anomaly was marked by the user

## Unlabeling and deleting segments
- `Unlabeling` segments means the you simply remove specific segments from display, without triggering the `learning` process for hastic.
To `unlabel` specific segments from the graph you need to:
    - Enter `labeling` mode (described above)
    - Pressing the `U` key on your keyboard will enable ![image](https://user-images.githubusercontent.com/22073083/53336191-a578e600-390e-11e9-96f6-2886bb765f46.png) (unlabeling) mode
    - Hold down `Ctrl` button on Windows or `Cmd` on Mac and drag the cursor while holding down `left mouse button` to mark segments for unlabeling.
    - Unlabeled segments should disappear
    - Click the button with the ![image](https://user-images.githubusercontent.com/22073083/52721912-b4c96c80-2fbb-11e9-8c88-bbf9a7f510fe.png) (chart) icon to apply changes and exit unlabeling mode.


- `Deleting` segments means the you remove specific segments from display, and force Hastic to start `learning` process. Hastic will take deleted segments into account and avoid detection of similar patterns.
To delete specific segments you need to:
    - Enter `labeling` mode (described above)
    - Pressing the `D` key on your keyboard will enable ![image](https://user-images.githubusercontent.com/22073083/52722880-8a78ae80-2fbd-11e9-92bd-8cdef75a1e0a.png) (deleting) mode
    - Hold down `Ctrl` button on Windows or `Cmd` on Mac and drag the cursor while holding down `left mouse button` to label segments for deletion.
    - Deleted segments will change color to chosen `Deleted color` and will have thick black borders around them:
![image](https://user-images.githubusercontent.com/22073083/53336610-d9084000-390f-11e9-8b5d-8f25a2e9f18e.png)

    - Click the button with the ![image](https://user-images.githubusercontent.com/22073083/52721912-b4c96c80-2fbb-11e9-8c88-bbf9a7f510fe.png) (chart) icon to apply changes and exit deleting mode.
    - Hastic will now start learning again, based on updated segments list.

## Inspecting

Each analytic unit has `Inspect` mode. It shows detection progress on the current timerange. 
`Inspect` button becomes available after learning. Metric parts become underlined with detection statuses when analytic unit is in `Inspect` mode.
![image](https://user-images.githubusercontent.com/1989898/56644944-63a5bb00-6685-11e9-8bbb-b4e76b1a4b97.png)
> Note: you can `Inspect` only one analytic unit at a time.

