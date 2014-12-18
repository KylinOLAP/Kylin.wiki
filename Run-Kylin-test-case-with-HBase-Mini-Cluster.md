## Run test case with HBase Mini Cluster

Kylin is moving as many as possible unit test cases from sandbox to HBase mini cluster, so that user can run some test easily in local without a hadoop sandbox; 

An utility class "com.kylinolap.common.util.HBaseMiniclusterMetadataTestCase" is created for this purpose; It will:

* 	Startup a HBase minicluster and update KylinConfig with the dynamic configurations;
* 	Create Kylin metadata tables and six example cube tables;
* 	Import the hbase data from a tar ball from local: examples/test_case_data/minicluster/hbase-export.tar.gz
* 	Shutdown minicluster and cleanup KylinConfig cache;

To use this in a test case, you need:
* 	Make sure JAVA_HOME is properly; and you may need give a bigger heap size configuration for JVM, for example: -Xms2048m -Xmx4096m -XX:PermSize=512m -XX:MaxPermSize=1024m
* 	Call HBaseMiniclusterMetadataTestCase.startupMinicluster() in the test case BeforeClass method; 
* 	Call HBaseMiniclusterMetadataTestCase.shutdownMiniCluster() in the test case AfterClass method;

### 1.	Login
* 	POST http://yourhost/kylin/api/user/authentication
* 	Currently, kylin uses [basic authentication](http://en.wikipedia.org/wiki/Basic_access_authentication).
* 	After auth, client should go f ollowing requests with cookies. 