1. Download the XAMPP installer from http://sourceforge.net/projects/xampp/ and run it
	* Uncheck all components except *Server / Apache* and *Program Languages / PHP*
	* Follow the instructions until the installation is complete (ignore any warnings). Don't open the XAMPP control panel just yet.
2. Open the file `C:\xampp\php\php.ini` and remove the leading semi-colon from the line reading `;extension=php_openssl.dll`. Save the file.
3. Download the Composer installer from http://getcomposer.org/download/ and run it
	* Browse to `C:\xampp\php\php.exe` when the installer asks for the path to php.exe
4. Download the msysgit installer from http://code.google.com/p/msysgit/ and run it
	* Use the default options on all screens except at *Adjusting your PATH environment*, there you must select *Run Git from the Windows Command Prompt*.
5. Start the XAMPP Control Panel
	* Click the *Config* button and check Apache under *Autostart of modules*, then click *Save*
	* Start Apache by clicking the *Start* button in the middle of the window
6. While still in the XAMPP Control Panel, click *Shell* to launch a command prompt in the XAMPP directory. Then, run the following commands, one by one:

```
cd htdocs
git clone git://github.com/Jalle19/xbmc-video-server.git
cd xbmc-video-server
composer install
.\src\protected\yiic createinitialdatabase
```

#### Updating on Windows

Open the XAMPP Control Panel and click the Shell button to launch a command prompt in the XAMPP directory. Then, run the following commands one by one:


```
cd htdocs\xbmc-video-server
git pull
composer install
.\src\protected\yiic migrate --interactive=0
```