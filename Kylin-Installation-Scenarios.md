Depending on different use cases Kylin can be installed differently. There are two major scenarios:

# All-in-one installation

If you are free to install Kylin on your hadoop CLI machine or Hadoop sandbox, this is the most convenient scenario, for it puts everything in a single machine.



![all-in-one-installation](https://github.com/KylinOLAP/Kylin/blob/gh-pages/docs/installation/Picture1.png)

For normal users, the application in the above picture means `Kylin Web`, which contains a web interface for cube building, querying and all sorts of management. Kylin Web launches a query engine for querying and a cube build engine for building cubes. These two engines interact with the components in Hadoop CLI, like hive and hbase.

For more details please visit [All-in-one installation](https://github.com/KylinOLAP/Kylin/wiki/All-in-one-installation).

# Separate Installation

Applications does not necessarily mean Kylin Web, it can also be any test cases or java applications running at your local IDE(query engine and cube build engine can be launched programmatically in your code). In this case, it is no longer reasonable to assume that all the Kylin components reside in the same machine as your Hadoop CLI.  Fortunately, Kylin still works under such condition with proper settings on your CLI machine.

![install-seperately](https://github.com/KylinOLAP/Kylin/blob/gh-pages/docs/installation/Picture2.png)

For more details please visit [Separate Installation](https://github.com/KylinOLAP/Kylin/wiki/Separate-Installation)