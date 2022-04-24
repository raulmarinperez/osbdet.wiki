Welcome to the OSBDET wiki!

The course environment is mainly used via Jupyter which is started at boot time. In order to prevent any conflict with another potential Jupyter deployment running locally, the Jupyter deployment in OSBDET is bound to the URL [http://localhost:28888](http://localhost:28888).

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164974060-a2c7a25a-1e56-4843-81e5-cef4832825b9.png">

The Jupyter service is started by the `osbdet` local user, whose password is `osbdet123$`. By the way, the `osbdet123$` password is constantly used for every user and service so, if you're asked for a password, it's very likely that the password you have to type in is this one.

The `osbdet` user is a `sudoer`, which means it can elevate its privileges by using sudo. That'll be the way you have to start some of the services as you'll see below. In order to do so, you'll need to **open a Terminal inside Jupyter** by clicking the `New -> Terminal` menu option:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164974287-6538e105-9760-4ee7-8906-74c944f9cb10.png">

# Using Hadoop
OSBDET includes a vanilla Hadoop deployment to see the processing and storage capabilities of the framework. It's only used to run some `small MapReduce jobs` to understand how the framework works, and to play around with the storage layer, `HDFS`, from the others frameworks available in the course environment (ex. Nifi, Spark).

Start Hadoop by running the `hadoop-start.sh` script in the terminal window:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164974523-1f6ab4b5-43ec-4699-a3a4-584881a26e77.png">

The following URLs are handy to access some of the UIs:

* **HDFS Web UI ([http://localhost:50070/explorer.html](http://localhost:50070/explorer.html)) -** Web user interface to explore HDFS, the distributed filesystem in Hadoop.

   <img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164974567-7b39cd59-bfa2-4c8f-8183-bcc1cd21f392.png">

* **YARN Web UI ([http://localhost:8088/cluster](http://localhost:8088/cluster)) -** Web user interface to explore YARN, the component handling the hardware resources to run the jobs.
   
   <img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164974655-d2ec63b7-dbe3-4777-b44c-5b0f8c67e3bb.png">

Once you're done with Hadoop and, in order to release some resources and make your computer faster, you should stop it by using the `hadoop-stop.sh` script:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164974761-5ca8ffaf-237d-4274-904b-dc2ae9f09ea6.png">

# Using MinIO
MinIO is the on-premise object store added to the course environment. There is a `systemd service` that will be used to control its lifecycle.

The service is stopped at boot time and it has to be started manually whenever is needed. In order to do so, you need to start the service with administrator privileges by issuing the command `sudo service minio start`. It's good practice to double check that the service is up and running before moving on by running the command `sudo service minio status`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164974933-ad8e7740-97da-4ef2-bc48-7e7f2db89e41.png">

Press key `q` to leave the status message displayed above.

MinIO's Web UI is available at the URL [http://localhost:9001](http://localhost:9001):

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164987616-02797c4c-d6b2-42da-87ca-0561b12613f1.png">

Once you're done with MinIO, it's highly suggested that you stop the service with the command `sudo service minio stop`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164974978-b67fd99d-c355-4694-9991-ef88d93b85db.png">

# Using Apache Kafka
Apache Kafka is the streaming storage framework used in our courses. As in other frameworks in the course environment, there is a `systemd service` hiding the complexity of starting and stopping the different components in Kafka.

The service is stopped at boot time and it has to be started manually when you need it. The command `sudo service kafka start` will run the Kafka components with the right privileges. As with other services, double check that the service is up and running by issuing the command `sudo service kafka status`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164975165-d2450567-f640-479d-afc0-d0ec25ad63ae.png">

Press key `q` to leave the status message displayed above.

Once you're done with Kafka, you should stop the service to release resources with the command `sudo service kafka stop`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164975208-e7042b0d-397d-4a58-a609-b157af22d329.png">

# Using Apache NiFi
Our course environment uses Apache NiFi for Data Ingestion, which can be started with the command `nifi.sh start` from the terminal window:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164975299-c00f7a20-7cbd-4035-a5b0-d8224498e240.png">

The Web UI is accessible through the URL [http://localhost:28080/nifi/](http://localhost:28080/nifi/):

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164975321-9009ad56-521c-4d09-9233-db8507e9e0a4.png">

Once you're done with NiFi, don't forget stopping it with the command `nifi.sh stop`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164975348-91e65120-43aa-4fc7-afbe-a72a286db461.png">

# Using Apache Spark
Apache Spark is the main framework for our Big Data courses; being an unified processing framework help us teach the different processing paradigms: batch processing, stream processing, graph processing and machine learning at scale.

Jupyter and PySpark are already configured to leverage Apache Spark without having to do anything special, although your PySpark scripts should start with the following lines in order to find the right libraries before the execution:

```
import findspark
findspark.init()

from pyspark.context import SparkContext
from pyspark.sql.session import SparkSession


sc = SparkContext.getOrCreate()
spark = SparkSession(sc)
...
```

# Using Apache Airflow
This is one of the new technologies added to the course environment, and it's used to show the way the execution of multiple technologies can be properly orchestrated to implement use cases that, eventually, could complement each other.

Airflow is not started at boot time and has to be started via an existing `systemd service` called airflow. The command `sudo service airflow start` starts the service and, as it happens with the other services already introduced, it's a good practice to double check that the service is up and running with the command `sudo service airflow status`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164984292-4101e009-cefb-4213-b694-c08681284dc5.png">

Press key `q` to leave the status message displayed above.

Airflow's Web UI is accessible via the URL [http://localhost:8080/home](http://localhost:8080/home):

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164984361-a647dab6-b45b-4170-b6d8-50e0ff24b4ef.png">

Once you're done with Airflow, you should stop the service to release resources with the command `sudo service airflow stop`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164984388-51fda5d9-6f85-4045-8e9b-bbdc81b96f3b.png">

# Using MariaDB
MariaDB is the RDBMS available in the course environment and, as you might guess at this point, it's not started automatically at boot time. There is a `systemd service` available to start it up and shut it down when needed.

MariaDB is started by executing the command `sudo service mariadb start`; double check that is up and running by issuing the command `sudo service mariadb status`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164984637-db65b9f5-e241-47dc-8a3b-6d351e945c41.png">

Press key `q` to leave the status message displayed above.

In my classes we use the available command line interface most of the time; there is an `osbdet` user with password `osbdet123$` who has access to MariaDB by executing the command `mariadb -u osbdet -p` and providing the password when asked:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164984763-208fdad0-62bb-4683-870a-b07c18d3ceb4.png">

_Note: nothing will show up while you're typing your password, that's expected (security mechanism)._

Once you're done with MariaDB, you should stop the service to release resources with the command `sudo service mariadb stop`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164984835-fec7a768-2682-42de-8c50-1b887177ccd6.png">

# Using MongoDB
MongoDB is the NoSQL database used in our courses and, as with most of the services included, it's not started automatically at boot time. To start it up you have to use the `sudo service mongodb start`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164985309-eb10e9f7-adf2-40b3-bf3c-5f83e4a3ab0b.png">

Press key `q` to leave the status message displayed above.

The `mongosh` command is available to use the MongoDB instance; no user nor password is needed:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164985402-5c656203-34fc-48eb-afad-6dea23bf768f.png">

Once you're done with MongoDB, you should stop the service to release resources with the command `sudo service mongodb stop`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164985421-4d430999-d4c0-4d00-803f-8bc88cee61d7.png">

# Using Apache Superset
Data visualization is one of the most important things in a project as it helps analyze data and insights easily. Apache Superset is an open source Business Intelligence tool that can be connected to MariaDB and display data stored in one of the databases.

The `systemd service` is not started at boot time, and you need to execute the command `sudo service superset start` to start it up. Remember to run the command `sudo service superset status` to be sure that the service is up and running:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164985611-066d7031-6567-45ab-974c-5f79afc446a4.png">

Press key `q` to leave the status message displayed above.

Superset's Web UI is available in the following URL [http://localhost:28880/](http://localhost:28880/):

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164985652-ef9d19ad-324e-47a1-836b-b80009402519.png">

Once you're done with Superset, you should stop the service to release resources with the command `sudo service superset stop`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164985715-a4945f03-2d50-4c03-b843-c5be080fd6da.png">

# Using the Truck Fleet Simulator
The Truck Fleet Simulator is an IoT data generator used to take the first steps with stream processing. There is a `systemd service` available which, by the way, it's not started at boot time. The command `sudo service truckfleet-sim start` starts the service and you should double check that the service is up and running by issuing the command `sudo service truckfleet-sim status`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164985950-097a8ca6-3562-4b06-9330-1f3ce29801fc.png">

Press key `q` to leave the status message displayed above.

You can check that simulator is actually producing data by running the command `tail /opt/truckfleet-sim/truck-sensor-data/all-streams.txt`; if you see some output, congratulations! your simulator is working properly:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164986073-0688b106-c08a-4a08-ad68-daf3d9250913.png">

Once you're done with the simulator, you should stop the service to release resources with the command `sudo service truckfleet-sim stop`:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/15977445/164986114-fd45116e-67b7-4953-9e17-8665e5ea4433.png">

