# How to install kylin in our Hadoop cluster?
## 1	Environment
We can open the Kylin’ code directory and read the pom.xml, and find some components version:
### 1.1	Install hadoop cluster
&lt;hadoop2.version2.4.1</hadoop2.version>
&lt;hbase-hadoop2.version>0.98.0-hadoop2</hbase-hadoop2.version>
&lt;hive.version>0.13.0</hive.version>

Attach:
1) When you build the cube and get this error: java.net.ConnectException: to 0.0.0.0:10020 failed on connection exception, you can try to change this file.
config ${hadoop install}/etc/hadoop/mapred-site.xml, and add this code:
<property>
 <name>mapreduce.jobhistory.address</name>
 <value>host:10020</value>
</property>

Execute this cmd after the configuration:
$ mr-jobhistory-daemon.sh start historyserver

2) The version of hadoop which Hbase used must be same as the hadoop cluster.
For example:
In Hbase0.98.0-hadoop2 use hadoop 2.2.0, if your hadoop cluster is 2.4.1, then you need to replace all the hadoop jars from 2.2.0 to 2.4.1.
### 1.2	Install other components
Command hadoop, hive, hbase is workable on your hadoop cluster, this step can read this link https://github.com/KylinOLAP/Kylin/wiki/On-Hadoop-CLI-installation
<javaVersion>1.7</javaVersion>
Maven
Git
Tomcat (CATALINA_HOME being set)
Npm

## 2 Install Kylin
### 2.1	Run the deploy.sh
