[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)


***
## Caspar Add
### HTTP Request
  `POST` | `HOST:PORT`/api/v1/caspars

#### Body parameters
>`name` Label to give to the caspar instance [ Default Caspar ]
>
>`ipAddr` IP Address of the caspar instance [ 127.0.0.1 ]
>
>`amcpPort` Port of the caspar instance [ 5250 ]  

### Example

```Javascript
    {
	"ipAddr":"127.0.0.1",
	"name":"Caspar1"
    }
```

### HTTP Return
A JSON object describing the created caspar instance

```Javascript
{
    "object": "Caspar1",
    "producers": {},
    "consumers": {},
    "channels": {},
    "layers": {},
    "playlists": {},
    "medias": {},
    "id": 1,
    "casparCommon": {
        "name": "Default Caspar",
        "id": 2,
        "ipAddr": "127.0.0.1",
        "amcpPort": 5250,
        "oscDefaultPort": null,
        "oscPredefinedClient": [],
        "logLevel": null,
        "mediaPath": null,
        "logPath": null,
        "templatePath": null,
        "thumbnailsPath": null,
        "pgmId": null,
        "pvwId": null,
        "mvId": null,
        "online": false,
        "socket": null,
        "casparVersion": null,
        "casparPath": null,
        "channelsNb": 0,
        "medias": {}
    }
}
```


***
## Caspar Restart
### HTTP Request
  `POST` | `HOST:PORT`/api/v1/caspars\/   `casparId`/restart

#### Body parameters
>`name` Label to give to the caspar instance [ Default Caspar ]
>
>`ipAddr` IP Address of the caspar instance [ 127.0.0.1 ]
>
>`amcpPort` Port of the caspar instance [ 5250 ]  

### Example

```Javascript
    {
	"ipAddr":"127.0.0.1",
	"name":"Caspar1"
    }
```

### HTTP Return
A JSON object describing the created caspar instance

```Javascript
{
    "object": "Caspar1",
    "producers": {},
    "consumers": {},
    "channels": {},
    "layers": {},
    "playlists": {},
    "medias": {},
    "id": 1,
    "casparCommon": {
        "name": "Default Caspar",
        "id": 2,
        "ipAddr": "127.0.0.1",
        "amcpPort": 5250,
        "oscDefaultPort": null,
        "oscPredefinedClient": [],
        "logLevel": null,
        "mediaPath": null,
        "logPath": null,
        "templatePath": null,
        "thumbnailsPath": null,
        "pgmId": null,
        "pvwId": null,
        "mvId": null,
        "online": false,
        "socket": null,
        "casparVersion": null,
        "casparPath": null,
        "channelsNb": 0,
        "medias": {}
    }
}
```
