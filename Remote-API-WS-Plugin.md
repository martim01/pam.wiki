# /x-pam/ws/plugin
This is a read only websocket connection. It provides live updates from the currently selected monitor/test plugin.

The websocket message format is JSON and dependant on the current plugin. All messages have the following general form
```yaml
{
    "plugin" : {
        "type" : string, either "monitor" or "test",
        "name" : string, the name of the plugin sending the message
    }
    "data" : { plugin dependant JSON object }
}
```
