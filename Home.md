Right now lines 14 and 15 in the JavaScript files define the departure stations and their abbreviated description.
  fetchDeparture('3012430', '3010011', 'Hov',1);
  fetchDeparture('3010011', '3012430', 'JBT',2);

Station 3010011 is the Jernbanetorget Subway station in Oslo.
Station 3012430 is the Hovseter Subway station in Oslo.

Also note that the query requests subway departures only. This is defined in line 49 in the same JavaScript "transporttypes=Metro". Removing this parameter will cause the request to fetch any mode of transportation.

The code is based on the Pebble examples Simple Analog Watch and PebbleKit JS Weather, together with the Hovseter code I wrote earlier.
