## Introduction
PAM provides a RESTful API allowing a remote connection to
* Change settings of the unit
* Download, delete and upload wav files
* Manage AoIP sources

It also provides a websocket connection that allows
* Realtime notification of settings changing
* Realtime data from various monitor and test plugins

There is a Remote API panel accessible from the Settings page where the user can
* Enable/Disable the Remote API
* Enable/Disable the Websocket server
* Set the port number that the Remote API should run on
* Set the network interface that the Remote API should run on

## Endpoints

* [/x-pam](https://github.com/martim01/pam/wiki/Remote-API-Base)
* [/x-pam/settings](https://github.com/martim01/pam/wiki/Remote-API-Settings)
* [/x-pam/wav](https://github.com/martim01/pam/wiki/Remote-API-Wav)
* [/x-pam/wav/[wavfile_name]](https://github.com/martim01/pam/wiki/Remote-API-Wav-name)
* [/x-pam/aoip](https://github.com/martim01/pam/wiki/Remote-API-AoIP)
* [/x-pam/plugins](https://github.com/martim01/pam/wiki/Remote-API-Plugins)
* [/x-pam/plugins/monitor](https://github.com/martim01/pam/wiki/Remote-API-Plugins-Monitor)
* [/x-pam/plugins/monitor/[plugin_name]](https://github.com/martim01/pam/wiki/Remote-API-Plugins-Monitor-name)
* [/x-pam/plugins/test](https://github.com/martim01/pam/wiki/Remote-API-Plugins-Test)
* [/x-pam/plugins/test/[plugin_name]](https://github.com/martim01/pam/wiki/Remote-API-Plugins-Test-name)
* [/x-pam/plugins/generator](https://github.com/martim01/pam/wiki/Remote-API-Plugins-Generator)
* [/x-pam/plugins/generator/[plugin_name]](https://github.com/martim01/pam/wiki/Remote-API-Plugins-Generator-name)

## Websocket Endpoints
* [/x-pam/ws](https://github.com/martim01/pam/wiki/Remote-API-WS-Base)
* [/x-pam/ws/setting](https://github.com/martim01/pam/wiki/Remote-API-WS-Setting)
* [/x-pam/ws/plugin](https://github.com/martim01/pam/wiki/Remote-API-WS-Plugin)

