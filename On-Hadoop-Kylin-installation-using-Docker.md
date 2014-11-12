With help of SequenceIQ, we have put together a fully automated method of creating a Kylin cluster (along with Hadoop, HBase and Hive). The only thing you will need to do is to pull the container from the official Docker repository by using the commands listed below:

### Pre-Requisite

1. Docker (If you don't have Docker installed, follow this [link](https://docs.docker.com/installation/#installation))
2. Minimum RAM - 4Gb (We'll be running Kylin, Hadoop, HBase & Hive)


```
docker pull sequenceiq/kylin
```

Once the container is pulled you are ready to start playing with Kylin. Get the following helper functions from our Kylin GitHub [repository](https://github.com/sequenceiq/docker-kylin/blob/master/ambari-functions) - _(make sure you source it)._

```
 wget https://github.com/sequenceiq/docker-kylin/blob/master/ambari-functions
 source ambari-functions
 # kylin-deploy-cluster <number_of_nodes>
 kylin-deploy-cluster 3
```

You can specify the number of nodes you'd like to have in your cluster (3 in this case). Once we installed all the necessary Hadoop
services we'll build Kylin on top of it and then you can reach the UI on: 
```
#Ambari Dashboard
http://<container_ip>:8080
# username/paswword : admin/admin
```
Make sure HBase is running. 
```
#Kylin Dashboard
http://<container_ip>:9080
# username/paswword : ADMIN/KADMIN
```
The default credentials to login are: `admin:KADMIN`. The cluster is pre-populated with sample data and is ready to build cubes as shown [here](https://github.com/KylinOLAP/Kylin/wiki/Kylin-Cube-Creation-Tutorial).
  