After implementing https://github.com/hastic/hastic-grafana-graph-panel/issues/64 everything connected to analytics is stored on `hastic-server`.

Analytics state is associated with a panel URL (e.g. `http://localhost:3000/d/gKmjfNAmk/hastic?panelId=2`) which is unique for every panel.

Analytics state example:
```json
{
  "analyticUnits": [
    {
      "name": "peak",
      "color": "#FF99FF",
      "type": "PEAK",
      "id": "1XQGI3Mm6gS3Srz9",
      "visible": true
    },
    {
      "name": "drop",
      "color": "#82B5D8",
      "type": "DROP",
      "id": "d2KD33KoCmm2xp4",
      "visible": false
    }
  ]
}
```
Thus, everything you do cannot be canceled. It will immediately be stored on server