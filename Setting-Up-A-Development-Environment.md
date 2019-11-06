The DDMS build system is ant based. Our preferred development IDE is Eclipse, coupled with AspectJ weaving plugins. The database is Postgres with PostGIS. We do not have Docker images.

## Install Eclipse

### Install Eclipse

Go to the Eclipse downloads website and install Eclipse Enterprise Edition. Most likely you don’t want to install the latest version of Eclipse because it may have issues with the AJDT plugin. <span></span> [Check this site first to see what version of Eclipse to download:](https://www.eclipse.org/ajdt/)

### Install AJDT

1.  Install a version of AJDT that is compatible with your Eclipse. You need to make sure the version numbers line up. This is an Aspect weaving plugin which we use on the server project primarily to assist with transaction and request management.
2.  In Eclipse go to ‘help -> Install New Software’
3.  Enter this URL in the input field ‘[http://dist.springsource.org/release/AJDT/configurator/](http://dist.springsource.org/release/AJDT/configurator/)’

## Install Oracle Java 8

It is not required to install Oracle Java into your Eclipse, however it is recommended because the GeoRegistry is tested with Oracle java and is not guaranteed to work with the Open JDK. Additionally, Oracle java is faster than the open source competitors. Therefore, we recommend installing Oracle Java 8 and configuring your Eclipse to use it.

## Install The Database Software

The DDMS currently only supports PostgreSQL 9.5.

1.  Install PostgreSQL 9.5 using whatever method you prefer.
2.  Install PostGIS 2.2+ into your PostgreSQL.

## Install Tomcat 8.5

1. Download and extract Tomcat 8.5 to a local directory on your filesystem. Do not use Eclipse WTP to download and manage Tomcat, our ant scripts do not support it.
2. [Download GeoServer 2.9.1 from here](https://raw.githubusercontent.com/terraframe/DDMS/master/installer-stage/tomcat/webapps/geoserver-2.9.1.war) and place it into Tomcat's webapps directory.
3. [Download ODK Aggregate from here](https://raw.githubusercontent.com/terraframe/DDMS/master/installer-stage/tomcat/webapps/ODKAggregate.war) and place it into Tomcat's webapps directory. Rename the war file to be 'DDMSMobile.war'. 
4. Download these jars and place them into your `tomcat/lib` directory.
    * [credentialsSingleton.jar](https://raw.githubusercontent.com/terraframe/DDMS/master/installer-stage/tomcat/tomcat64/lib/credentialsSingleton.jar)
    * [runwaysdk-tomcatcl](https://raw.githubusercontent.com/terraframe/DDMS/master/installer-stage/tomcat/tomcat64/lib/runwaysdk-tomcatcl-2.0.5.jar)

## Download and Load the DDMS Into Eclipse

### 1\. Load DDMS Into Eclipse

The DDMS Github project currently uses git lfs. Mostly that is to support the build system, you don't need it for local development.

1.  Clone the DDMS locally
    * git clone https://github.com:terraframe/ddms.git
2.  Open Eclipse and import the DDMS directory (DDMS/DDMS). This DDMS repository is divided into many different sub-projects. The DDMS project is the core DDMS webapp, the rest are supporting projects.

### 2\. Configure the DDMS

1. The root database credentials are set in the `profiles/default/server/database.properties`.
2. Set a path to your tomcat installation by setting `deploy.root` in `profiles/default/common/terraframe.properties`
3. Set a path to your DDMS project by setting `local.root` in `profiles/default/common/terraframe.properties`
4. If you need to change your database port you may do so in `profiles/default/server/database.properties`

Do not ever commit these changes.

## 3\. Build your database

