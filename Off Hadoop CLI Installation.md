Off-Hadoop-CLI installation is usually for devlopment use, when developpers want to run kylin test cases or applications at their development machine. The scenario is depicted at https://github.com/KylinOLAP/Kylin#off-hadoop-cli-installation.


By following this tutorial, you will be able to build kylin cubes by running a specific test case, and you can further run other test cases against the cubes having been built. **Kylin Web will be bypassed in this tutorial.**, if you do need `Kylin Web` please refer to https://github.com/KylinOLAP/Kylin#on-hadoop-cli-installation.


## Environment (the hadoop CLI)

Off-Hadoop-CLI installation requires you having a hadoop CLI machine (or a hadoop sandbox) as well as your local develop machine. To make things easier we strongly recommend you starting with running Kylin on a hadoop sandbox, like <http://hortonworks.com/products/hortonworks-sandbox/>. In the following tutorial we'll go with **Hortonworks Sandbox 2.1**. 

### Start Hadoop

In Hortonworks sandbox, ambari helps to launch hadoop:

	ambari-agent start
	ambari-server start
	
With both command successfully run you can go to ambari home page at <http://yoursandboxip:8080> to check everything's status. By default ambari disables Hbase, you'll need manually start the `Hbase` service.

### Misc

On the CLI side, you'll have to make sure the following requirements are met (skip step 1~3 if you're using hortonworks sandbox):

1. Command `hadoop`, `hive`, `hbase` is workable on your hadoop CLI
2. `<your sandbox ip> sandbox.hortonworks.com sandbox` is added to /etc/hosts
3. `username: root, password: hadoop` is added and granted root permissions
4. If you're using a sandbox, check `core-site.xml` in your Hadoop sandbox to ensure fs.defaultFS is set to hdfs://sandbox.hortonworks.com:8020


## Environment (local machine)


### Install maven:

The latest maven can be found at <http://maven.apache.org/download.cgi>, we create a symbolic so that `mvn` can be run anywhere.

	cd ~
	wget http://apache.proserve.nl/maven/maven-3/3.2.3/binaries/apache-maven-3.2.3-bin.tar.gz
	tar -xzvf apache-maven-3.2.3-bin.tar.gz 
	ln -s /root/apache-maven-3.2.3/bin/mvn /usr/bin/mvn


	
## Run test cases

First clone the Kylin project to your local:

	git clone https://github.com/KylinOLAP/Kylin.git
	
Install Kylin artifacts to the maven repo

	mvn clean install -DskipTests

Run a end-to-end cube building test

 
	mvn test -Dtest=com.kylinolap.job.BuildCubeWithEngineTest -DfailIfNoTests=false
	
Run other tests, the end-to-end cube building test is exclueded

	mvn test
