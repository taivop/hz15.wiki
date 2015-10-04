# /recent

Return JSON array of recent _n_ data points.

Arguments:
* _n_: number of rows to return.

Example: http://demo.sencis.co/recent/?n=1

# /room

Return list of measurements from the specified room.

Arguments: _rooms_: comma-separated list of room names.

Example: http://demo.sencis.co/room/?rooms=ants,data

# /room_new

Return list of measurements from the specified room. If at least 2 measurements are available, then length is guaranteed to be 300 datapoints acquired by interpolating existing data linearly and sampling at regular intervals.

Arguments: _room_: room name, _fromdate_: timestamp of first desired measurement,  _todate_: timestamp of last desired measurement.

# /suite2/suite2.html


Arguments: _sensor_: sensor for which data is to be visualised, _color_: color of line in chart, _duration_: amount of time (in ms) to look back to.

Example: http://demo.sencis.co/suite2/suite2.html?sensor=sound&color=%234daf4a