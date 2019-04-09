# How to build EclipseLink

This is a guide for new users to build EclipseLink locally

## Table of Contents  
* [EclipseLink 3.0+](#mvnbuild)
    * [Prerequisities](#prereq)
    * [Developer build](#devbuild)
    * [Travis build](#trbuild)
    * [Oracle build](#orabuild)
    * [Customized build](#cstbuild)
* [EclipseLink 2.x](#antbuild)  

## **!!! Under construction !!!** <a name="mvnbuild"/>EclipseLink 3.0+

### <a name="prereq"/>Prerequisite steps:

* [Set up EclipseLink](Setting-up-EclipseLink)
* **_(optional)_** Set up local database to run tests on
* **_(optional)_** [Set up Oracle Maven Repository](https://docs.oracle.com/middleware/1221/core/MAVEN/config_maven_repo.htm) - contains [3rd party libraries](https://wiki.eclipse.org/EclipseLink/Dependencies#Third_Party_Dependencies) under [OTN License terms](https://www.oracle.com/technetwork/licenses/standard-license-152015.html)
    * to build [Oracle DB](https://www.oracle.com/database/) specific extensions 
    * to run tests against [Oracle DB](https://www.oracle.com/database/) 
* **_(optional)_** Set up local WebLogic ([download](https://www.oracle.com/technetwork/middleware/weblogic/downloads/wls-main-097127.html))

### Required tools:

* JDK 8 or 11.0.2 ([download](https://www.oracle.com/technetwork/java/javase/downloads/index.html))
* Apache Maven 3.6.0+ ([download](http://maven.apache.org/download.cgi))


### <a name="devbuild"/>Default developer build

`mvn install`

performs the build and runs SRG tests on inmemory [Apache Derby DB](https://db.apache.org/derby/derby_downloads.html#For+Java+8+and+Higher) with server side tests on [WildFly](https://wildfly.org/downloads/)


### <a name="trbuild"/>Default Travis build

`mvn install -Poss-release,mysql,test-lrg`

performs the build including source and javadoc bundles and runs LRG tests on local [Mysql DB](https://dev.mysql.com/downloads/mysql/5.7.html#downloads) with server side tests on [WildFly](https://wildfly.org/downloads/)

**NOTE:** Every PR must pass this build before being merged to master


### <a name="orabuild"/>Oracle DB build

`mvn install -Poracle`

performs the build including [Oracle DB](https://www.oracle.com/database/) specific extensions and runs SRG tests on local [Oracle DB](https://www.oracle.com/database/) with server side tests on [WildFly](https://wildfly.org/downloads/)


### <a name="cstbuild"/>Customized build

`mvn install -P<database>,<applicationServer>,<testGroup>`

where .  
`<database>` = `derby`, `mongo`, `mysql`, `oracle` .  
`<applicationServer>` = `glassfish`, `weblogic`, `wildfly` .  
`<testGroup>` = `test-srg`, `test-lrg`

notable system properties:   
`-Dtest.properties.file=/path/to/someDB.properties` - custom database server related properties .  
`-Dtestjee.properties.file=/path/to/someAS.properties` - custom application server related properties .  
`-Ddb.driver.groupId=...`, `-Ddb.driver.artifactId=...`, `-Ddb.driver.version=...` - Maven coordinates of custom JDBC driver .  

See [default property files](https://github.com/rfelcman/eclipselink/tree/Mavenize_EclipseLink/buildsystem/mavenize/test.properties) in the repository for more details about the content of property files.


## <a name="antbuild"/>EclipseLink 2.x

build instructions for older versions can be found @ https://wiki.eclipse.org/EclipseLink/Building#Build

To install built artifacts into local maven repository, run full build using `ant -f antbuild.xml build-distribution` and then install artifacts by running:
```
ant -f uploadToNexus.xml -DsnapshotId=local -DsnapshotURL=file:///path/to/m2-repo \
 -Drelease.version=3.0.0 -Dbuild.type=SNAPSHOT -Dgit.hash=local \
 -Dmavenant.dir=/folder/with/maven-ant-tasks-2.1.3.jar -Dversion.string=3.0.0.qualifier
``` 