Welcome to the microservice wiki!

masterUserName

masterAtcs!

use  airTrafficDB;

<pre>
create table air_traffic_queue(
   queue_id INT NOT NULL AUTO_INCREMENT,
   plane_id INT NOT NULL,
   type VARCHAR(40) NOT NULL,
   size VARCHAR(40) NOT NULL,
   PRIMARY KEY ( queue_id )
);

</pre>

