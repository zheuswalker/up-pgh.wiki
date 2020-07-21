### Case: Server crashes after an hour or two

`Solution:`

* **Alter Apache Configuration File**<br/>
`sudo nano /etc/apache2/sites-enabled/ { configuration file }`  

* **Add on All Host**<br/>
`ServerName { hostname - for_ex [s1.rxbox.app] }`

* **Port 50002 ( For Backend-API )**<br/>
` Add to <Directory ...`<br/>
 	`RewriteEngine On`


* **Change Prefork Modules**<br/>
`sudo nano /etc/apache2/mods-available/mpm_prefork.conf `<br/>
* _Change it to this_<br/><br/>
`<IfModule mpm_prefork_module>`<br/>
        `StartServers                     256`<br/>
        `MinSpareServers           256`<br/>
        `MaxSpareServers          10`<br/>
        `ServerLimit               256`<br/>
        `MaxRequestWorkers         256`<br/>
        `MaxConnectionsPerChild   1000`<br/>
`</IfModule>`<br/>

**Turn Off Keep Alive**

`sudo nano /etc/apache2/apache2.conf`<br/>
> _change KeepAlive to Off_

**Use Electron for more minimal front-end [website] process**

_Check if NodeJs is installed_ <br/>
`nodejs -v`

**To install**<br/>
`sudo apt-get update`<br/>
`sudo apt-get install nodejs`<br/>
`sudo apt-get install npm`<br/>
`nodejs -v`<br/>

**Install NATIVEFIER**<br/>
`npm install -g nativefier`<br/>

`go to installation directory`<br/>
`cd /home/Desktop/`<br/>
`mkdir LifeLine `<br/>
`cd LifeLine`<br/>

**Create the Desktop App**<br/>
`nativefier --name 'LifeLine' 'https://host'`

* _--name is the a app name_ <br/>
run `nativefier --help `for more info.

After creating the native desktop app<br/>
simply run `./LifeLine`


After Tuning the server, the image below shows the Load Average for the Entire 24 Hrs [non-stop]<br/>
![Load Averages](https://imgur.com/qZ24tuo.png)