For our pilot project, we will use the Apache Cassandra database to collect the number of people counted from our nodes since the last transmitted reading, and store this count based on node id and timestamp. Cassandra has the ability to collect and analyze massive volumes of data in sequence at extremely high velocity to get the clearest picture to provide the historical people count to our visualization platform.

Cassandra is a superior NoSQL database platform for many types of Big Data challenges. Cassandra’s data model is an excellent fit for handling data in sequence regardless of datatype or size. When writing data to Cassandra, data is sorted and written sequentially to disk. When retrieving data by row key and then by range, you get a fast and efficient access pattern due to minimal disk seeks – time series data is an excellent fit for this type of pattern. Cassandra allows businesses to identify meaningful characteristics in their time series data as fast as possible to feed our dashboards and visualizations.

The simplest model (a single row per node) for storing our time series data is creating a wide row of data for each node. We will use the node id as the row key. The timestamp of the reading will be the column name and the peopleCount the column value. Since each column is dynamic, our row will grow as needed to accommodate the data. We will also get the built-in sorting of Cassandra to keep everything in order. Each row can accommodate up to 2 billion columns of data.

Here is the create statement for our table:<br/>
`USE people_counter;`<br/><br/>
`CREATE TABLE iot_people_counter (`<br/>
`node text,`<br/>
`event_time timestamp,`<br/>
`peopleCount int,`<br/>
`PRIMARY KEY (node,event_time)`<br/>
`);`<br/>

Insert a few rows into our table:<br/>
`INSERT INTO iot_people_counter(node,event_time,peopleCount)`<br/>
`VALUES (’OT-9000-1’,’2015-07-07 07:01:00′,1);`<br/>

`INSERT INTO iot_people_counter(node,event_time,peopleCount)`<br/>
`VALUES (’OT-9000-1’,’2015-07-07 07:02:00′,3);`<br/>

`INSERT INTO iot_people_counter(node,event_time,peopleCount)`<br/>
`VALUES (’OT-9000-1’,’2015-07-07 07:03:00′,9);`<br/>

`INSERT INTO iot_people_counter(node,event_time,peopleCount)`<br/>
`VALUES (’OT-9000-1’,’2015-07-07 07:04:00′,5);`<br/>

A simple query looking on all data from one node:<br/>
`SELECT event_time,peopleCount`<br/>
`FROM iot_people_counter`<br/>
`WHERE node=’OT-9000-1’;`<br/>

A range query looking between two dates:<br/>
`SELECT peopleCount`<br/>
`FROM iot_people_counter`<br/>
`WHERE node=’OT-9000-1’`<br/>
`AND event_time > ’2013-04-03 07:01:00′`<br/>
`AND event_time < ’2013-04-03 07:04:00′;`<br/>


