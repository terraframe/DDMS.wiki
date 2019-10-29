## DDMS

For this project we're using DDMS master (trunk). We are not branching. You will need some data in your database or you won't be able to properly test data import/export. Since this feature-set is being developed for India, I recommend we use an India backup for development. Get your DDMS database set up by:  

1.  Update to head (resolve conflicts, etc). Build the DDMS project.
2.  Using an FTP client, download Indiaddms(1617)date.zip.
3.  Create a launch configuration, call it `Restore Indiaddms (date)`. Your main class is `dss.vector.solutions.util.BackupDevImporter`. In arguments, paste the exact path to your downloaded backup file.
    1.  Check the bin setting in database.properties (ex: `databaseBinDirectory=/usr/lib/postgresql/9.4/bin`)
    2.  Check deploy.root setting in terraframe.properties (ex: `deploy.root=/home/justin/development/tomcat8`)
    3.  Check local.root setting in terraframe.properties (ex: `local.root=/home/justin/workspace/MDSS`)
4.  Run the launch. This will take some time as it will restore the backup.
5.  In `MDSS/launches`, run the `DDMS - Deploy` launch to deploy the new changes to your tomcat server.

## ODK Aggregate

First set up your Postgres. Look at this SQL and do what it says. You probably can't just run the file as is.  

[Postgres setup.sql](https://raw.githubusercontent.com/terraframe/DDMS/master/documents/wiki/odkenv/create_db_and_user.sql)  

ODK Aggregate is a WAR which can be downloaded here:  

[ODKAggregate.war](https://github.com/terraframe/DDMS/raw/master/installer-stage/tomcat/webapps/ODKAggregate.war)

[Official Download Link](https://github.com/opendatakit/aggregate/releases/tag/v1.4.15_Production)  

Copy (and extract) the WAR file to your tomcat webapps directory.  

Download these files and put them into `webapps/ODKAggregate/WEB-INF/classes`. You will need to modify jdbc.properties to set your Postgres port. You also open up `security.properties` and set `security.server.hostname` to your internal ip address (NOT LOCALHOST and not 127.0.0.1). You can find your internal ip address using ifconfig (inet addr of your network adapter).  
[jdbc.properties](https://raw.githubusercontent.com/terraframe/DDMS/master/documents/wiki/odkenv/jdbc.properties)  
[security.properties](https://raw.githubusercontent.com/terraframe/DDMS/master/documents/wiki/odkenv/security.properties)  

Once running you should be able to hit ODKAggregate at:  

[http://localhost:8080/ODKAggregate](http://localhost:8080/ODKAggregate)  

The default credentials are ddms / ##odk_ddms1  

## ODK Collect via Android Emulation

If you don't want to use your cell phone for development you can follow these steps to use an Android emulator. Otherwise, just download ODK Collect on your phone from the Google play store and skip to the bottom of these steps.  

Download and install android studio.  

[https://developer.android.com/studio/index.html](https://developer.android.com/studio/index.html)  

Once installed, this command launches intellij for me although it obviously depends on where you installed android-studio:  

`/usr/local/android-studio/bin/studio.sh`

Once Intellij is running, you can access the AVD Manager from [Tools -> Android -> AVD Manager], or so they say. This didn't work out of the box for me, so if you're in the same situation follow this guy's advice:  

[https://stackoverflow.com/questions/47173708/why-avd-manager-options-are-not-showing-in-android-studio/47727706#47727706](https://stackoverflow.com/questions/47173708/why-avd-manager-options-are-not-showing-in-android-studio/47727706#47727706)  

Now launch the AVD manager and starting walking through the prompts, selecting whatever android device you want to run. Make sure you select one that has the play store:  

![](https://raw.githubusercontent.com/terraframe/DDMS/master/documents/wiki/odkenv/avdmanager.png)

Once your emulator is running, download ODK Collect from the play store.  

Open ODK Collect and in the server settings put the same internal IP address that we placed into `security.properties` up above. Your sever url should look something like:  

http://172.16.5.8:8080/ODKAggregate

Now all that's left to do is upload some forms to your ODKAggregate server, you can use these as an example:  

[ddms_states_districts.xml](https://raw.githubusercontent.com/terraframe/DDMS/master/documents/wiki/odkenv/ddms_states_districts.xml)  
[itemsets.csv](https://raw.githubusercontent.com/terraframe/DDMS/master/documents/wiki/odkenv/itemsets.csv)  

Once the forms exist on your ODKAggregate server, you can pull them onto your ODK Collect. Once they're pulled into ODK Collect, you can use "Create new blank form" to enter data based on that form definition.