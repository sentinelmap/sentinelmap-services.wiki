We will Explore [SentinelMap Services](https://devs.sentinelmap.eu/) interface. We will learn to register and obtain a key, so that we can use [SentinelMap](https://www.sentinelmap.eu)'s tiles as a base-map in our own pages.

## Registration

Point your browser to [https://devs.sentinelmap.eu](https://devs.sentinelmap.eu/). You will be greeted by a login page.

![SentinelMap Services Login](https://raw.githubusercontent.com/sentinelmap/sentinelmap-services/master/wiki/img/dashboard_walkthrough/login_tile.png)

Clicking on the login with *Github* button will redirect us to *Github's* authorization page.

Note: for now logging in with [github](https://github.com/) is the only way to register with *SentinelMap Services*

![Authorization form in GithHub](https://raw.githubusercontent.com/sentinelmap/sentinelmap-services/master/wiki/img/dashboard_walkthrough/authorization.png)

We will be redirected to *SentinelMap Services* main interface.

![Main User Interface](https://raw.githubusercontent.com/sentinelmap/sentinelmap-services/master/wiki/img/dashboard_walkthrough/userinterface_main.png)

We can notice there is no tile usage for the current month (we haven't used any yet); there is no key information too, but we will remedy quickly.

## Create and Use a Key

Clicking on the add key (+) button will open a modal to add a key.

![Adding a new key](https://raw.githubusercontent.com/sentinelmap/sentinelmap-services/master/wiki/img/dashboard_walkthrough/adding_new_key.png)

Now we have a brand new key all for us to play with.

![The key drilldown section](https://raw.githubusercontent.com/sentinelmap/sentinelmap-services/master/wiki/img/dashboard_walkthrough/key_drilldown.png)

First, we better rename the project. A little explanation: we consider each key as a project, since the key itself is a means to the end of serving tiles for your project. Renaming each key according to your project name is strongly encouraged, since it is a way to track down where each key is used.

![Rename a project](https://raw.githubusercontent.com/sentinelmap/sentinelmap-services/master/wiki/img/dashboard_walkthrough/project_rename.png)

Now you can get the key and use it in an actual project. To do so, copy the key to the clipboard. You can highlight the key hash in the page and copy it (ctrl+c), or use the button provided.

![Copy a key to the clipboard](https://raw.githubusercontent.com/sentinelmap/sentinelmap-services/master/wiki/img/dashboard_walkthrough/copy_key.png)

Now you can set up your map. You can follow our [1 minute start](https://github.com/sentinelmap/sentinelmap-services/wiki/Leaflet-QGIS-GDAL-1-minute-start) guide.

