
[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  channelSetInput
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/channels/`channelId`/producers/`producerId`    

### BODY

#### PARAMS

> `name`
>
#### EXAMPLE
```Javascript
{
		"name":"Test Screen"
	}
```

### HTTP RETURN

#### Error message
```Javascript
{
		"object":"message",
		"code":500,
		"type":"AMCP protocol error"}
```

#### Succes message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Channel's input switched"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  channelGet
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/channels/`channelId`    

### HTTP RETURN

#### Return : the requested channel instance
```Javascript
{
		"object":"Channel",
		"id":2,
		"name":"PGM",
		"videoMode":null,
		"consumers":{},
		"consumersNb":0,
		"producers":{},
		"casparCommon":{
		"name":"Caspar1",
		"id":1,
		"ipAddr":"127.0.0.1",
		"amcpPort":5250,
		"oscDefaultPort":6250,
		"oscPredefinedClient":[],
		"logLevel":null,
		"mediaPath":"media/",
		"logPath":"log/",
		"templatePath":"/media/skg/DATA/SOFTWARE/CasparCG Server/template/",
		"thumbnailsPath":"thumbnail/",
		"pgmId":2,
		"pvwId":3,
		"mvId":1,
		"online":true,
		"socket":null,
		"xmlHandler":{
		"XMLStringParam":"/media/skg/DATA/DOCUMENTS/git/CasparCGAPI/utilities/API/caspar.config",
		"isFile":false},
		"casparVersion":"2.1.0.472 dc2e94b Beta 2",
		"casparPath":"/media/skg/DATA/SOFTWARE/CasparCG Server/",
		"channelsNb":3,
		"medias":{}},
		"backgroundLayer":10,
		"selectedInput":1,
		"state":[],
		"audioLevels":{},
		"layers":{},
		"lastLayerId":20}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  channelGetAll
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/channels    

### HTTP RETURN

#### Return : an array containing all the channel instances
```Javascript
[[1,
		{
		"object":"Channel",
		"id":1,
		"name":"MVW",
		"videoMode":null,
		"consumers":{},
		"consumersNb":0,
		"producers":{},
		"casparCommon":{
		"name":"Caspar1",
		"id":1,
		"ipAddr":"127.0.0.1",
		"amcpPort":5250,
		"oscDefaultPort":6250,
		"oscPredefinedClient":[],
		"logLevel":null,
		"mediaPath":"media/",
		"logPath":"log/",
		"templatePath":"/media/skg/DATA/SOFTWARE/CasparCG Server/template/",
		"thumbnailsPath":"thumbnail/",
		"pgmId":2,
		"pvwId":3,
		"mvId":1,
		"online":true,
		"socket":null,
		"xmlHandler":{
		"XMLStringParam":"/media/skg/DATA/DOCUMENTS/git/CasparCGAPI/utilities/API/caspar.config",
		"isFile":false},
		"casparVersion":"2.1.0.472 dc2e94b Beta 2",
		"casparPath":"/media/skg/DATA/SOFTWARE/CasparCG Server/",
		"channelsNb":3,
		"medias":{}},
		"backgroundLayer":10,
		"selectedInput":0,
		"state":[],
		"audioLevels":{},
		"layers":{},
		"lastLayerId":20,
		"patterId":0}],
		[2,
		{
		"object":"Channel",
		"id":2,
		"name":"PGM",
		"videoMode":null,
		"consumers":{},
		"consumersNb":0,
		"producers":{},
		"casparCommon":{
		"name":"Caspar1",
		"id":1,
		"ipAddr":"127.0.0.1",
		"amcpPort":5250,
		"oscDefaultPort":6250,
		"oscPredefinedClient":[],
		"logLevel":null,
		"mediaPath":"media/",
		"logPath":"log/",
		"templatePath":"/media/skg/DATA/SOFTWARE/CasparCG Server/template/",
		"thumbnailsPath":"thumbnail/",
		"pgmId":2,
		"pvwId":3,
		"mvId":1,
		"online":true,
		"socket":null,
		"xmlHandler":{
		"XMLStringParam":"/media/skg/DATA/DOCUMENTS/git/CasparCGAPI/utilities/API/caspar.config",
		"isFile":false},
		"casparVersion":"2.1.0.472 dc2e94b Beta 2",
		"casparPath":"/media/skg/DATA/SOFTWARE/CasparCG Server/",
		"channelsNb":3,
		"medias":{}},
		"backgroundLayer":10,
		"selectedInput":1,
		"state":[],
		"audioLevels":{},
		"layers":{},
		"lastLayerId":20}],
		[3,
		{
		"object":"Channel",
		"id":3,
		"name":"PVW",
		"videoMode":null,
		"consumers":{},
		"consumersNb":0,
		"producers":{},
		"casparCommon":{
		"name":"Caspar1",
		"id":1,
		"ipAddr":"127.0.0.1",
		"amcpPort":5250,
		"oscDefaultPort":6250,
		"oscPredefinedClient":[],
		"logLevel":null,
		"mediaPath":"media/",
		"logPath":"log/",
		"templatePath":"/media/skg/DATA/SOFTWARE/CasparCG Server/template/",
		"thumbnailsPath":"thumbnail/",
		"pgmId":2,
		"pvwId":3,
		"mvId":1,
		"online":true,
		"socket":null,
		"xmlHandler":{
		"XMLStringParam":"/media/skg/DATA/DOCUMENTS/git/CasparCGAPI/utilities/API/caspar.config",
		"isFile":false},
		"casparVersion":"2.1.0.472 dc2e94b Beta 2",
		"casparPath":"/media/skg/DATA/SOFTWARE/CasparCG Server/",
		"channelsNb":3,
		"medias":{}},
		"backgroundLayer":10,
		"selectedInput":0,
		"state":[],
		"audioLevels":{},
		"layers":{},
		"lastLayerId":21}]]
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  channelLayerGetAll
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/channels/`channelId`/layers    

### HTTP RETURN

#### Return : an array containing all the layer instances of the channel
```Javascript
[[3,
		{
		"object":"Layer",
		"id":3,
		"name":"Layer 1",
		"layerId":20,
		"channelId":2,
		"selectedInput":1,
		"posX":0,
		"posY":0,
		"scaleX":1,
		"scaleY":1,
		"casparCommon":{
		"name":"Caspar1",
		"id":1,
		"ipAddr":"127.0.0.1",
		"amcpPort":5250,
		"oscDefaultPort":6250,
		"oscPredefinedClient":[],
		"logLevel":null,
		"mediaPath":"media/",
		"logPath":"log/",
		"templatePath":"/media/skg/DATA/SOFTWARE/CasparCG Server/template/",
		"thumbnailsPath":"thumbnail/",
		"pgmId":2,
		"pvwId":3,
		"mvId":1,
		"online":true,
		"socket":null,
		"xmlHandler":{
		"XMLStringParam":"/media/skg/DATA/DOCUMENTS/git/CasparCGAPI/utilities/API/caspar.config",
		"isFile":false},
		"casparVersion":"2.1.0.472 dc2e94b Beta 2",
		"casparPath":"/media/skg/DATA/SOFTWARE/CasparCG Server/",
		"channelsNb":3,
		"medias":{}},
		"isActive":false}]]
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  channelEdit
### HTTP Request
`PUT` | `apiUrl`/api/v1/caspars/`casparId`/channels/`channelId`    

### BODY

#### PARAMS

> `name`
>
#### EXAMPLE
```Javascript
{
		"name":"Edited Channel"
	}
```

### HTTP RETURN

#### Return : a description of the edited parameters. If a parameters is unkown, it is returned with the "not found" value.
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":{
		"name":"Edited Channel"}}
```
