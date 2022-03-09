# /x-pam/ws/plugin
This is a read only websocket connection. It provides live updates from the currently selected monitor/test plugin.

The websocket message format is JSON and dependant on the current plugin. All messages have the following general form
```yaml
{
    "plugin" : {
        "type" : string, either "monitor" or "test",
        "name" : string, the name of the plugin sending the message
    }
    "data" : plugin dependant JSON object or array
}
```

## Plugins

### Meters and AngleMeters
The following message is sent as the "data" payload every time the meters update
If two channels only
```yaml
[
    {
        "channel" : "Left",
        "level" : double - the current levels in dbFS
    },
    {
        "channel" : "Right",
        "level" : double - the current levels in dbFS
    },
    {
        "channel" : "M",
        "level" : double - the current levels in dbFS
    },
    {
        "channel" : "S",
        "level" : double - the current levels in dbFS
    },
]
```
else
```yaml
[
    {
        "channel" : integer - the channel number,
        "level" : double - the current levels in dbFS
    },...
]
```

### LTC
The following message is sent as the "data" payload every time an LTC "packet" is decoded
```yaml
{
    "date" : string, date in format Y-m-d,
    "time" : string, time in format H:M:S:Frames,
    "volume" : double, amplitude of signal in dbFS,
    "fps" : double, frames per second,
    "mode" : string, one of "Not specified", "8-bit", "Date", "Page/Line",
    "date_format" : string, one of "Unknown", "SMPTE", "BBC", "TVE", "MTD,
    "clock" : string, one of "External" or "Internal",
    "colour" : boolean, true if colour flag is set
}
```

### Aoip Info
The following message is sent as the "data" payload every time the audio buffer is processed
```yaml
{
    "audio" : {
        "timestamp" : integer, the current timestamp,
        "time" : {
            "transmitted" : string, the time the current audio buffer was transmitted in format Y-m-d H:M:S:ms,
            "received" : string, the time the current audio buffer was received in format Y-m-d H:M:S:ms,
            "played" : string, the time the current audio buffer was displayed/played out in format Y-m-d H:M:S:ms,
            "latency" : double, the latency between the "transmitted" time and the "received" time in milliseconds,
            "slip" : double, the difference between the current latency and the latency first calculated
        },
        "frame" : {
            "size" : integer, the size of the frame in bytes,
             "duration" : integer, the duration of the frame in milliseconds
        },
    }
}
```
The following message is sent as the "data" payload every time the session info changes
```yaml
{
    "session" : {
        "name" : string, the name of the current session,
        "type" : string, the type of current session,
        "refclock" : {
            "type" : string, the type of the reference clock for this session,
            "version" : string, the PTP version of the reference clock,
            "id" : string, the Id of the reference clock,
            "domain" : integer, the PTP domain
        },
        "sdp" : string, the SDP,
        "subsession" : [
            {
                "id" : string, the id of the subsession,
                "source" : string, the source ip address,
                "codec" : string, the source codec,
                "samplerate" : integer, the sample rate of the subsession,
                "channels" : integer, the number of channels in the subsession,
                "sync_timestamp": integer, the timestamp at the epoch,
                "refclock" : {
                    "type" : string, the type of the reference clock for this session,
                    "version" : string, the PTP version of the reference clock,
                    "id" : string, the Id of the reference clock,
                    "domain" : integer, the PTP domain
            },...
        ]
    }
}
```

The following message is sent as the "data" payload every time QoS data is received
```yaml
{
   "qos" : {
        "time" : string, time QoS received in format H:M:S:ms,
        "kbits" : {
            "average" : double, average kbit/s received,
            "current" : double, current kbit/s received,
            "max" : double, maximum kbit/s received,
            "min" : double, minimum kbit/s received
        },
        "lost" : {
            "total" : integer, total packets lost,
            "average" : double, average fraction of packets lost/packets received per second,
            "max" : double, maximum fraction of packets lost/packets received per second,
            "min" : double, minimum fraction of packets lost/packets received per second
        },
        "packets" : {
            "total" : integer, total number of packets received
        },
        "interpacket" : {
            "average" : double, average gap between packets in milliseconds,
            "current" : double, current gap between packets in milliseconds,
            "max" : double, maximum gap between packets in milliseconds,
            "min" : double, minimum gap between packets in milliseconds
        },
        "jitter" : double, current jitter,
        "ts-df" : double, current TS-DF,
        "SR" : string, either "na" if no SR packets have been received, else time of last packet in format H:M:S:ms,
        "NTP" : string, either "na" if no NTP packets have been received, else time of last packet in format H:M:S:ms, 
        "timestamp" : {
            "errors" : integer, number of timestamp discontinuities
    }
}
```


