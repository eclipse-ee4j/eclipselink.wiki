This is a guide for new users to build EclipseLink locally

## Table of Contents  
* [EclipseLink 3.0+](#mvnbuild)
    * [Prerequisities](#prereq)
    * [Developer build](#devbuild)
    * [Travis build](#trbuild)
    * [Oracle build](#orabuild)
    * [Customized build](#cstbuild)
* [EclipseLink 2.x](#antbuild)  

## <a name="mvnbuild"/>EclipseLink 3.0+

### <a name="prereq"/>Prerequisite steps:

* [Set up EclipseLink](Setting-up-EclipseLink)
* **_(optional)_** Set up local database to run tests on.
In this case except DB installation, is required to prepare test properties file in user home directory. It's possible copy some file from project. See: `buildsystem/mavenize/test.properties` directory.

Test property files from there are used if there is no any in user home directory (default DB connection and JEE server settings). File names are e.g. _el-test.mysql.properties_ for MySQL, _el-test.oracle.properties_ for Oracle DB.
Test property file has properties like `db.url`, `db.user`, `db.pwd`..... to describe connection to the testing DB. Property file from user home directory has higher priority, that file in `buildsystem/mavenize/test.properties` directory.

* **_(optional)_** [Set up Oracle Maven Repository](https://docs.oracle.com/middleware/1221/core/MAVEN/config_maven_repo.htm) - contains [3rd party libraries](https://wiki.eclipse.org/EclipseLink/Dependencies#Third_Party_Dependencies) under [OTN License terms](https://www.oracle.com/technetwork/licenses/standard-license-152015.html)
    * to build [Oracle DB](https://www.oracle.com/database/) specific extensions 
    * to run tests against [Oracle DB](https://www.oracle.com/database/) 

Note: This required because Oracle JDBC driver isn't available in Maven Central.
* **_(optional)_** Server side testing. Currently there is support for WildFly 15.0.1.Final, GlassFish 5.1 and Oracle WebLogic 12.2.1 (must be installed manually). WildFly and GlassFish are installed automatically during Maven build (server tests). Default installation directory for JEE servers is  `~/.eclipselinktests` (must be created).
* **_(optional)_** Set up local WebLogic ([download](https://www.oracle.com/technetwork/middleware/weblogic/downloads/wls-main-097127.html))

### Required tools:

* JDK 8 or 11.0.4 ([download](https://www.oracle.com/technetwork/java/javase/downloads/index.html))
* Apache Maven 3.6.0+ ([download](http://maven.apache.org/download.cgi))


### <a name="devbuild"/>Default developer build

`mvn install`

performs the build and runs SRG tests on inmemory [Apache Derby DB](https://db.apache.org/derby/derby_downloads.html#For+Java+8+and+Higher)

### <a name="devbuild_notests"/>Default developer build (without tests)

`mvn install -DskipTests`

performs the build without tests and without Oracle modules

### <a name="trbuild"/>Default build with LRG tests (MySQL)

`mvn verify -Pmysql,test-lrg`

performs the build including source and javadoc bundles and runs LRG tests on local [Mysql DB](https://dev.mysql.com/downloads/mysql/5.7.html#downloads) without server side tests.

### <a name="svrbuild"/>Server side tests (MySQL, WildFly)

`mvn verify -pl :org.eclipse.persistence.jpa.test -P server-test-jpa-lrg1,mysql`

`mvn verify -pl :org.eclipse.persistence.jpa.test -P server-test-jpa-lrg2,mysql`

performs the JPA server side tests on local [Mysql DB](https://dev.mysql.com/downloads/mysql/5.7.html#downloads) and [WildFly](https://wildfly.org/downloads/).

Note: JPA Server side tests are divided into two parts due Travis timeout limit.

### <a name="testbuild"/>Test execution examples
Core LRG tests (unit + integration) against MySQL DB

`mvn verify -pl :org.eclipse.persistence.core.test -P test-core-lrg,mysql`

and Oracle DB

`mvn verify -pl :org.eclipse.persistence.core.test -P test-core-lrg,oracle`

JPA LRG tests (unit + integration) against MySQL DB

`mvn verify -pl :org.eclipse.persistence.jpa.test -P test-jpa-lrg,mysql`

JPA JSE LRG tests against MySQL DB

`mvn verify -pl :org.eclipse.persistence.jpa.jse.test -Pmysql`

All LRG tests against MySQL DB (!!takes 2-6 hours depends on machine!!)

`mvn verify -Pmysql,test-lrg`

### <a name="trbuild"/>Default Travis build (MySQL, WildFly)

There are multiple tests called (core, MOXy, JPA, NoSQL, server side, OSGi....). These tests can't be called in single command due limits (timeout, log output) in Travis-CI environment.

See `script` section in `.travis.yml` file.

**NOTE:** Every PR must pass this build before being merged to the master branch.


### <a name="orabuild"/>Oracle DB build

`mvn install -Poracle`

performs the build including [Oracle DB](https://www.oracle.com/database/) specific extensions and runs SRG tests on local [Oracle DB](https://www.oracle.com/database/)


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