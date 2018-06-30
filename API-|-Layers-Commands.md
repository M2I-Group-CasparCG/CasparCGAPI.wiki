
[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  layerAdd
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/layers    

### BODY

#### PARAMS

> `name`
>
> `channelId`
>
> `posX`
>
> `posY`
>
> `scaleX`
>
> `scaleY`
>
#### EXAMPLE
```Javascript
{
		"name":"Layer 1",
		"channelId":3,
		"posX":0,
		"posY":0,
		"scaleX":1,
		"scaleY":1
	}
```

### HTTP RETURN

#### Return : the created layer instance
```Javascript
{
		"object":"Layer",
		"id":1,
		"name":"Layer 1",
		"layerId":20,
		"channelId":3,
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
		"isActive":false}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  layerSetInput
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/layers/`layerId`/producers/`producerId`    

### BODY
> No body required

### HTTP RETURN

#### Succes message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Layer Input Switched"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  layerStart
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/layers/`layerId`/start    

### BODY

#### PARAMS

> `name`
>
#### EXAMPLE
```Javascript
{
		"name":"Layer 1"
	}
```

### HTTP RETURN

#### Error message
```Javascript
{
		"object":"message",
		"code":500,
		"type":"AMCP protocol error",
		"description":{
		"command":"PLAY 3-22 route://1-1",
		"returnCode":500,
		"returnMessage":"Error on tcp socket"}}
```

#### Success Message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Layer started"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  layerStop
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/layers/`layerId`/stop    

### BODY

#### PARAMS

> `name`
>
#### EXAMPLE
```Javascript
{
		"name":"Layer 1"
	}
```

### HTTP RETURN

#### Success Message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Layer stoped"}
```

#### Error message
```Javascript
{
		"object":"message",
		"code":500,
		"type":"AMCP protocol error",
		"description":{
		"command":"STOP 3-22",
		"returnCode":500,
		"returnMessage":"Error on tcp socket"}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  layerGetAll
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/layers    

### BODY

#### PARAMS

> `name`
>
#### EXAMPLE
```Javascript
{
		"name":"Layer 1"
	}
```

### HTTP RETURN

#### Return : an array containing all the layer instances
```Javascript
[[1,
		{
		"object":"Layer",
		"id":1,
		"name":"editedName",
		"layerId":20,
		"channelId":3,
		"selectedInput":1,
		"posX":0.5,
		"posY":0.5,
		"scaleX":0.5,
		"scaleY":0.5,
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
		"isActive":false}],
		[2,
		{
		"object":"Layer",
		"id":2,
		"name":"Layer 1",
		"layerId":21,
		"channelId":3,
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
##  layerGet
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/layers/`layerId`    

### BODY

#### PARAMS

> `name`
>
#### EXAMPLE
```Javascript
{
		"name":"Layer 1"
	}
```

### HTTP RETURN

#### Return : the requested layer instance
```Javascript
{
		"object":"Layer",
		"id":2,
		"name":"Layer 1",
		"layerId":21,
		"channelId":3,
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
		"isActive":false}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  layerEdit
### HTTP Request
`PUT` | `apiUrl`/api/v1/caspars/`casparId`/layers/`layerId`    

### BODY

#### PARAMS

> `name`
>
> `posX`
>
> `posY`
>
> `scaleX`
>
> `scaleY`
>
#### EXAMPLE
```Javascript
{
		"name":"editedName",
		"posX":0.5,
		"posY":0.5,
		"scaleX":0.5,
		"scaleY":0.5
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
		"name":"editedName",
		"posX":0.5,
		"posY":0.5,
		"scaleX":0.5,
		"scaleY":0.5}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  layerDelete
### HTTP Request
`DELETE` | `apiUrl`/api/v1/caspars/`casparId`/layers/`layerId`    

### HTTP RETURN

#### Succes message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Layer deleted"}
```
