# PREFACE

## Target Readers
This article is for hadoop experts who what to deploy Kylin on his own hadoop cluster. We will assume that you are already familiar with Hadoop operations on Linux.

## Difference compared to [On-Hadoop-CLI-installation](https://github.com/KylinOLAP/Kylin/wiki/On-Hadoop-CLI-installation)
On-Hadoop-CLI-installation is meant to help fresh users to try out Kylin installation on their **sandbox**(hpd or cloudera). It's an automated script that minimize users' interference. However, it might fail in the face of a real, complicated Hadoop cluster environment. Advanced Kylin users are highly recommended to follow this wiki to accommodate Kylin into their own environment.

# PREREQUISITES
* Tomcat installed, with CATALINA_HOME exported. ([quick help](https://github.com/KylinOLAP/Kylin/wiki/On-Hadoop-CLI-installation#install-tomcat))
* Maven installed, with `mvn` command accessible at shell. ([quick help](https://github.com/KylinOLAP/Kylin/wiki/On-Hadoop-CLI-installation#install-maven)) 
* Npm installed, with command `npm` accessible at shell. ([quick help](https://github.com/KylinOLAP/Kylin/wiki/On-Hadoop-CLI-installation#install-npm))
* Kylin git repo cloned.

# STEPS
