### [0.5.1] - not released yet
#### Changed
- Minor Grafana 7.x UI fixes [#464](https://github.com/hastic/hastic-grafana-app/pull/464)

### [0.5.0] - 10-14-2020
#### Fixed
- Unavailable analytic units in Grafana 7.1+ [#450](https://github.com/hastic/hastic-grafana-app/issues/450)
- Grafana 7.1+ legend displacement [#455](https://github.com/hastic/hastic-grafana-app/issues/455)

### [0.4.0] - 07-23-2020
#### Added
- Grafana 7 support [#442](https://github.com/hastic/hastic-grafana-app/issues/442)

#### Changed
- Minor UI improvements: [#389](https://github.com/hastic/hastic-grafana-app/issues/389), [#423](https://github.com/hastic/hastic-grafana-app/issues/423)

### [0.3.9] - 03-06-2020
#### Added
- Import analytic units [#404](https://github.com/hastic/hastic-grafana-app/pull/404)
- Export analytic units [#403](https://github.com/hastic/hastic-grafana-app/pull/403)

#### Fixed
- TypeError: Cannot read property 'isUp' of undefined [#398](https://github.com/hastic/hastic-grafana-app/issues/398)

#### Changed
- Do not disable "Apply" button when analytic unit in LEARNING state [#401](https://github.com/hastic/hastic-grafana-app/issues/401)
- Do not show "Reconnect" button if hastic datasource is not selected [#413](https://github.com/hastic/hastic-grafana-app/issues/413)
- Show status code and status text when hastic datasource is not available [#413](https://github.com/hastic/hastic-grafana-app/issues/413)
- Show progress when reconnecting to hastic datasource [#412](https://github.com/hastic/hastic-grafana-app/issues/412)
- Remove duplication of "reconnect to hastic server" button [#414](https://github.com/hastic/hastic-grafana-app/issues/414)

### [0.3.8] - 2019-11-07
#### Changed
- Single analytic unit in webhook image instead of multiple [#357](https://github.com/hastic/hastic-grafana-app/issues/357)
- Segments icons in tooltip [#376](https://github.com/hastic/hastic-grafana-app/issues/376)

#### Fixed
- Error while saving analytic unit: this._datasourceRequest is undefined [#207](https://github.com/hastic/hastic-grafana-app/issues/207)
- Images in webhooks don't have detections [#387](https://github.com/hastic/hastic-grafana-app/issues/387)

### [0.3.7] - 2019-10-07
#### Added
- Anomaly analytic unit: tooltip for Alpha / Confidence [#313](https://github.com/hastic/hastic-grafana-app/issues/313)
- Threshold line [#315](https://github.com/hastic/hastic-grafana-app/issues/315)
- Tooltips for "Delete", "Save" and "Detect" buttons [#341](https://github.com/hastic/hastic-grafana-app/issues/341)
- "No connection" message on timeout [#370](https://github.com/hastic/hastic-grafana-app/issues/370)

#### Changed
- Anomaly detector bounds switch: disabling to enabling [#358](https://github.com/hastic/hastic-grafana-app/issues/358)
- Add spaces in "Create analytic unit" button [#365](https://github.com/hastic/hastic-grafana-app/issues/365)
- Change segments icons in tooltip [#376](https://github.com/hastic/hastic-grafana-app/pull/376)

#### Fixed
- Error: can't read property 'type' of undefined [#353](https://github.com/hastic/hastic-grafana-app/issues/353)
- Handle HTTP 504 error [#366](https://github.com/hastic/hastic-grafana-app/issues/366)
- Panels are not rendered without a refresh sometimes [#223](https://github.com/hastic/hastic-grafana-app/issues/223)

### [0.3.6] - 2019-07-04
#### Added
- Show "Browser access type is not supported" message [#345](https://github.com/hastic/hastic-grafana-app/issues/345)

#### Changed 
- Inspect icon [#351](https://github.com/hastic/hastic-grafana-app/issues/351)
- Create / add labels [#342](https://github.com/hastic/hastic-grafana-app/issues/342)
- Disable alerts for webhook images rendering [#354](https://github.com/hastic/hastic-grafana-app/pull/354)
- Detect / Save buttons -> Apply [#347](https://github.com/hastic/hastic-grafana-app/issues/347)

### [0.3.5-1] - 2019-06-05
#### Fixed
- Grafana 5.x: analytic unit missing create button [#335](https://github.com/hastic/hastic-grafana-app/issues/335)

### [0.3.5] - 2019-06-04
#### Added
- Grafana 6 support [#318](https://github.com/hastic/hastic-grafana-app/issues/318)
- Analytic unit collapsing [#282](https://github.com/hastic/hastic-grafana-app/issues/282)

#### Fixed
- Grafana 6: this._newAnalyticUnit is undefined [#324](https://github.com/hastic/hastic-grafana-app/issues/324)
- Hidden analytic units in tooltip [#239](https://github.com/hastic/hastic-grafana-app/issues/239)
- HSR is shown in future [#317](https://github.com/hastic/hastic-grafana-app/issues/317)
- Double legend and tooltip for HSR [#316](https://github.com/hastic/hastic-grafana-app/issues/316)

#### Changed
- Fill confidence interval [#322](https://github.com/hastic/hastic-grafana-app/issues/322)
- Make `Save` button save segments [#321](https://github.com/hastic/hastic-grafana-app/issues/321)
- Make `Analytics` tab UI identical to `Metrics` tab [#282](https://github.com/hastic/hastic-grafana-app/issues/282)
- Split analytic unit view for Grafana 5.x and 6.x [#282](https://github.com/hastic/hastic-grafana-app/issues/282)

### [0.3.4] - 2019-05-20
#### Added
- HSR: Hastic signal representation [#258](https://github.com/hastic/hastic-grafana-app/issues/258)
- HSR in Inspect mode [#279](https://github.com/hastic/hastic-grafana-app/issues/279)
- UI for anomaly detector configuration [#270](https://github.com/hastic/hastic-grafana-app/issues/270)
- Labeling for anomalies [#281](https://github.com/hastic/hastic-grafana-app/issues/281)
- HSR for anomaly analytic unit [#302](https://github.com/hastic/hastic-grafana-app/issues/302)
- Save and cancel buttons for analytic units [#310](https://github.com/hastic/hastic-grafana-app/pull/310)

#### Fixed
- Thresholds error: from is NaN [#277](https://github.com/hastic/hastic-grafana-app/pull/277)
- Broken Detect button in Threshold / Anomaly analytic units [#283](https://github.com/hastic/hastic-grafana-app/issues/283)
- Color picker is broken [#275](https://github.com/hastic/hastic-grafana-app/issues/275)
- Confusing Save / Label / Apply / Detect buttons [#280](https://github.com/hastic/hastic-grafana-app/issues/280)
- HSR is not updated when anomaly analytic unit options are changed [#292](https://github.com/hastic/hastic-grafana-app/issues/292)
- Seasonality checkbox is disabled on clearing seasonality period input [#304](https://github.com/hastic/hastic-grafana-app/pull/304)
- Missing detections on a bigger zoom [#269](https://github.com/hastic/hastic-grafana-app/issues/269)

#### Changed
- Optional HSR [#273](https://github.com/hastic/hastic-grafana-app/issues/273)
- "Add analytic unit" button style [#285](https://github.com/hastic/hastic-grafana-app/issues/285)
- Anomaly analytic unit: fetch confidence bounds from server [#306](https://github.com/hastic/hastic-grafana-app/issues/306)

### [0.3.3] - 2019-04-24
#### Added
- Detection in selected time range (+ inspection mode) [#235](https://github.com/hastic/hastic-grafana-app/issues/235)

#### Fixed
- Can't use default datasource [#253](https://github.com/hastic/hastic-grafana-app/issues/253)

### [0.3.2] - 2019-04-08

#### Added
- Validate connection to hastic-server [#145](https://github.com/hastic/hastic-grafana-app/issues/145)

#### Changed 
- Synchronization with hastic-server [#64](https://github.com/hastic/hastic-grafana-app/issues/64)

#### Fixed
- Hastic datasource doesn't work with Grafana at sub-url [#227](https://github.com/hastic/hastic-grafana-app/issues/227)
- Errors from the beginning [#212](https://github.com/hastic/hastic-grafana-app/issues/212)
- Hastic Info isn't updated on datasource switch [#205](https://github.com/hastic/hastic-grafana-app/issues/205)
- Missing statuses and updates on saving [#230](https://github.com/hastic/hastic-grafana-app/issues/230)
- Hastic server at "" is not available [#166](https://github.com/hastic/hastic-grafana-app/issues/166)
- Analytic units' fields are not persisted [#240](https://github.com/hastic/hastic-grafana-app/issues/240)
- Error 500 should not set disconnect state [#229](https://github.com/hastic/hastic-grafana-app/issues/229)

### [0.3.1] - 2019-03-05
#### Added
- Hastic datasource [#120](https://github.com/hastic/hastic-grafana-app/issues/120)
- .zip release [#201](https://github.com/hastic/hastic-grafana-app/issues/201), thanks [@deniszh](https://github.com/deniszh)

#### Fixed
- Hastic doesn't work with Grafana behind https [#150](https://github.com/hastic/hastic-grafana-app/issues/150)

### [0.3.0] - 2019-02-26
#### Added
- Choose deleted segment color [#182](https://github.com/hastic/hastic-grafana-app/issues/182) 
- Unlabeled segments [#187](https://github.com/hastic/hastic-grafana-app/issues/187) 

#### Fixed
- Panel doesn't work at relative path [#135](https://github.com/hastic/hastic-grafana-app/issues/135) 
- Labeled segment is created on deletion [#184](https://github.com/hastic/hastic-grafana-app/issues/184)
- Hastic URL doesn't update [#172](https://github.com/hastic/hastic-grafana-app/issues/172)
- Threshold detection runs on creation [#177](https://github.com/hastic/hastic-grafana-app/issues/177)
- this.range is undefined [#191](https://github.com/hastic/hastic-grafana-app/issues/191)

#### Changed
- Rename to `corpglory-hastic-app` [#178](https://github.com/hastic/hastic-grafana-app/issues/178)
- Change deleted segment color to #00f0ff [#181](https://github.com/hastic/hastic-grafana-app/issues/181)
- Always show deleted segments [#183](https://github.com/hastic/hastic-grafana-app/issues/183)
- Change help section in analytic tab [#194](https://github.com/hastic/hastic-grafana-app/pull/194)
- Minor css changes [#192](https://github.com/hastic/hastic-grafana-app/issues/192)
- Rename labeled / deleted segments -> positive / negative [#196](https://github.com/hastic/hastic-grafana-app/issues/196)

### [0.2.8] - 2019-02-11
#### Added
- `No data` threshold [#134](https://github.com/hastic/hastic-grafana-app/issues/134)
- Show analytic unit Id [#74](https://github.com/hastic/hastic-grafana-app/issues/74)
- Threshold change button [#161](https://github.com/hastic/hastic-grafana-app/issues/161)
- Null selected analytics unit after selection [#174](https://github.com/hastic/hastic-grafana-app/issues/174)
- Active "delete" segment is hidden [#175](https://github.com/hastic/hastic-grafana-app/issues/175)

#### Fixed
- Not working "delete" with multiple hastic panels [#128](https://github.com/hastic/hastic-grafana-app/issues/128)
- Threshold value not saving [#131](https://github.com/hastic/hastic-grafana-app/issues/131)
- Panel not working at relative path [#135](https://github.com/hastic/hastic-grafana-app/issues/135)
- Deprecated AlertSrv in newer Grafana version (5.4+) [#137](https://github.com/hastic/hastic-grafana-app/issues/137)
- Table legend is not shown [#149](https://github.com/hastic/hastic-grafana-app/issues/149)
- TypeError: Cannot read property 'timeSrv' of undefined [#170](https://github.com/hastic/hastic-grafana-app/issues/170)
- Hastic server at "" is not available [#166](https://github.com/hastic/hastic-grafana-app/issues/166)

#### Changed
- Webhooks tab header without analytic units [#122](https://github.com/hastic/hastic-grafana-app/issues/122)
- Plugin type changed from "Panel" to "Application" [#99](https://github.com/hastic/hastic-grafana-app/issues/99)
- Move HASTIC_SERVER_URL to app config [#156](https://github.com/hastic/hastic-grafana-app/issues/156)
- Necessary double button push for entering delete mode [#173](https://github.com/hastic/hastic-grafana-app/issues/173)

### [0.2.7] - 2019-01-22

#### Added
- Help section to Analytics tab [#62](https://github.com/hastic/hastic-grafana-graph-panel/issues/62)
- Different detectors (pattern / threshold) support [#111](https://github.com/hastic/hastic-grafana-graph-panel/issues/111), [#113](https://github.com/hastic/hastic-grafana-graph-panel/issues/113)

#### Changed
- Transforming from `hastic-grafana-graph-panel` to `hastic-grafana-app`
- Send metric configuration after labeling [#121](https://github.com/hastic/hastic-grafana-graph-panel/issues/121)
- Get analytic unit types from server [#112](https://github.com/hastic/hastic-grafana-graph-panel/issues/112)

### [0.2.6] - 2018-12-07
#### Added
- Alerting web hooks tab hastic version [#101](https://github.com/hastic/hastic-grafana-graph-panel/issues/101)

#### Changed
- Remove built in alerting [#100](https://github.com/hastic/hastic-grafana-graph-panel/issues/100)

### [0.2.5] - 2018-12-03
#### Fixed
- Not sent request to hastic-server on deletion [#96](https://github.com/hastic/hastic-grafana-graph-panel/issues/96)
- HASTIC_SERVER_URL with slash in the end doesn't work [#93](https://github.com/hastic/hastic-grafana-graph-panel/issues/93)
- Analytic unit zombie status on deletion [#94](https://github.com/hastic/hastic-grafana-graph-panel/issues/94)

### [0.2.4] - 2018-11-19
> Supports only hastic-server of versions **0.2.3-alpha or greater**
#### Added
- Info tab [#61](https://github.com/hastic/hastic-grafana-graph-panel/issues/61)

#### Changed
- "Server is offline" error instead of "Unexpected error" [#48](https://github.com/hastic/hastic-grafana-graph-panel/issues/48)

#### Fixed
- Deleted segments are always visible [#76](https://github.com/hastic/hastic-grafana-graph-panel/issues/76)
- Error: cannot read property 'properties' of undefined [#81](https://github.com/hastic/hastic-grafana-graph-panel/issues/81)

### [0.2.3] - 2018-09-27
> Supports only hastic-server of versions **0.2.3-alpha or greater**
#### Added
- Highlight segments that were used in learning process [#63](https://github.com/hastic/hastic-grafana-graph-panel/issues/63)
- Display anti-segments [#66](https://github.com/hastic/hastic-grafana-graph-panel/issues/66)

#### Fixed
- Property 'type' of undefined in elasticsearch [#69](https://github.com/hastic/hastic-grafana-graph-panel/issues/69)
- Get datasource type from Grafana API [#70](https://github.com/hastic/hastic-grafana-graph-panel/issues/70)

### [0.2.1] - 2018-09-04
> Supports only hastic-server of versions **0.2.0-alpha or greater**
#### Changed
- Move analytic unit types to panel.json

### [0.2.0] - 2018-09-03
> Supports only hastic-server of versions **0.2.0-alpha or greater**
#### Fixed
- Wrong colors order [#49](https://github.com/hastic/hastic-grafana-graph-panel/issues/49)
- No crosshair [#50](https://github.com/hastic/hastic-grafana-graph-panel/issues/50)
- Analytic unit ID in tooltip instead of name [#56](https://github.com/hastic/hastic-grafana-graph-panel/issues/56)

### [0.1.0] - 2018-07-17
> Supports only hastic-server of versions **0.2.0-alpha or greater**
#### Fixed
- Choosing custom color for analytic unit [#31](https://github.com/hastic/hastic-grafana-graph-panel/issues/31)
- Deleting any analytic unit only deletes the first one [#33](https://github.com/hastic/hastic-grafana-graph-panel/issues/33)
- Problems with Singlestat and Piechart panels [#42](https://github.com/hastic/hastic-grafana-graph-panel/issues/42)