Kylin organizes all of its metadata(including cube descriptions and instances, projects, inverted index description and instances, jobs, tables and dictionaries) as a hierarchy file system. However, Kylin uses hbase to store it, rather than local file system. If you check your kylin configuration file (usually in /etc/kylin/kylin.properties) you will find such a line:

`# The metadata store in hbase`
`kylin.metadata.url=kylin_metadata_qa@hbase:sandbox.hortonworks.com:2181:/hbase-unsecure`

This indicates that the metadata will be saved as a htable called `kylin_metadata_qa`. You can scan the htable in hbase shell to check it out.

# Backup Metadata Store

Sometimes you need to backup the kylin metadata from hbase to your disk file system, typical scenarios are:

1. You need to erase all hbase tables(or re-install hbase), but you still want to save Kylin metadata, especially your cube definitions for future use)

2. After upgrading Kylin, you want to re-run the deploy script, which will override everything in the same hbase metadata store, you need to backup your current metadata and restore it after you finish deploying again.

In such cases, assuming you're on the hadoop CLI(or sandbox) where you ran deploy.sh, you can use:

`mkdir ~/meta_dump`

`hbase  org.apache.hadoop.util.RunJar  PATH_TO_KYLIN_FOLDER/job/target/kylin-job-x.x.x-SNAPSHOT-job.jar com.kylinolap.common.persistence.ResourceTool  copy /etc/kylin/kylin.properties ~/meta_dump `

to dump your metadata to your local folder ~/meta_dump.

# Restore Metadata Store

In case you find your metadata store messed up, and you want to restore to a previous backup:

first clean up the metadata store:

`hbase  org.apache.hadoop.util.RunJar  PATH_TO_KYLIN_FOLDER/job/target/kylin-job-x.x.x-SNAPSHOT-job.jar com.kylinolap.common.persistence.ResourceTool  reset  `

then upload the backup metadata in ~/meta_dump to Kylin's metadata store:

`hbase  org.apache.hadoop.util.RunJar  PATH_TO_KYLIN_FOLDER/job/target/kylin-job-x.x.x-SNAPSHOT-job.jar com.kylinolap.common.persistence.ResourceTool  copy ~/meta_dump /etc/kylin/kylin.properties  `


