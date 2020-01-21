Follow these steps to set up a new installation of the DDMS.

# You Will Need

Before you can begin installation, you will need:

* A computer with:
  * 64-bit Windows 7+
  * 8+ GB RAM
  * Administrator Privileges
* External port access through your firewall for 8080 (for HTTP) or 8443 (for HTTPS)
* A static IP address if you wish to access the machine outside your internal network
* A domain name (e.g. ddms.com) for HTTPS. You may purchase one of these from your favorite domain name registrar. You may associate this domain name with your static IP address.
* A Dropbox or Onedrive account, for usage in setting up automatic backups.
* A DDMS Installer executable, which can be downloaded from [the Releases section](https://github.com/terraframe/DDMS/releases) of this Github project.

# Installation

* Run the DDMS installer on the machine. The installer will guide you through the process of installing the DDMS and all its prerequisite software such as Java, Postgres, and Tomcat.
* If you would like to use HTTPS, [follow this guide](https://github.com/terraframe/DDMS/wiki/HTTPS-Setup-with-Lets-Encrypt).
* If you want the DDMS to start automatically when the server is rebooted, look for the DDMS service in the Windows Services manager and set it to Automatic there.
* TODO : Automating backups