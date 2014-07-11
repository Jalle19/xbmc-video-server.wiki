> This guide is still work in progress!

### Prerequisites

This guide assumes you have access to the Synology DSM web interface and that you have Putty or any other SSH client installed.

### 1. Installing dependencies

The first thing we need to is enable the web server (and PHP).

* Go to Control Panel -> Web Services and enable Web Station
* Click the Virtual Host button, then click Create. Enter "xbmc-video-server" in the "Sub-folder Name" column and your DNS name (e.g. mynas.dyndns.org) in the Hostname column, then click OK. 
* Finally, go to PHP Settings and uncheck the Enable PHP safe_mode_exec_dir access limitation setting. Also click the Select PHP extension button and enable the "phar" extension.
* Click Apply and close the window

### 2. Installing XBMC Video Server

Use Putty or any other SSH client to log in to your Synology. Use the username "root" and the password for your "admin" user. Once logged in, run the following commands:

```

```






