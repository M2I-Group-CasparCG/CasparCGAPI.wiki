
[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  casparAdd
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/    

### BODY

#### PARAMS

> `ipAddr`
>
> `name`
>
#### EXAMPLE
```Javascript
{
		"ipAddr":"casparIpAddr",
		"name":"Caspar1"
	}
```

### HTTP RETURN

#### Return : The created caspar instance
```Javascript
{
		"object":"Caspar",
		"producers":{},
		"consumers":{},
		"channels":{},
		"layers":{},
		"playlists":{},
		"medias":{},
		"id":2,
		"casparCommon":{
		"name":"Caspar1",
		"id":2,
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
		"medias":{}}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  casparRestart
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/restart    

### BODY
> No body required

### HTTP RETURN

#### Succes Response
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"successful restart"}
```

#### Error response
```Javascript
{
		"object":"message",
		"code":500,
		"type":"AMCP protocol error",
		"description":{
		"command":"RESTART",
		"returnCode":500,
		"returnMessage":"Error on tcp socket"}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  casparIni
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/ini/    

### BODY
> No body required

### HTTP RETURN

#### Return : an array with the 3 initialized channels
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
		"id":2,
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
		"online":false,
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
		"id":2,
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
		"online":false,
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
		"id":2,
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
		"online":false,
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
		"lastLayerId":20}]]
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  casparGet
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`    

### HTTP RETURN

#### Error : Return the error description
```Javascript
{
		"object":"message",
		"code":404,
		"type":"Ressource not found",
		"description":"caspar instance not found"}
```

#### Success : Return the requested caspar instance
```Javascript
{
		"object":"Caspar",
		"producers":{},
		"consumers":{},
		"channels":{},
		"layers":{},
		"playlists":{},
		"medias":{},
		"id":1,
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
		"medias":{}}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  casparGetAll
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/    

### HTTP RETURN

#### Return : an array containing the differents caspars instances
```Javascript
[[1,
		{
		"object":"Caspar",
		"producers":{},
		"consumers":{},
		"channels":{},
		"layers":{},
		"playlists":{},
		"medias":{},
		"id":1,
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
		"medias":{}}}],
		[2,
		{
		"object":"Caspar",
		"producers":{},
		"consumers":{},
		"channels":{},
		"layers":{},
		"playlists":{},
		"medias":{},
		"id":2,
		"casparCommon":{
		"name":"Caspar1",
		"id":2,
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
		"medias":{}}}]]
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  casparEdit
### HTTP Request
`PUT` | `apiUrl`/api/v1/caspars/`casparId`/    

### BODY

#### PARAMS

> `ipAddr`
>
> `name`
>
#### EXAMPLE
```Javascript
{
		"ipAddr":"127.0.0.1",
		"name":"editedName"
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
		"ipAddr":"127.0.0.1",
		"name":"editedName"}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  casparDelete
### HTTP Request
`DELETE` | `apiUrl`/api/v1/caspars/`casparId`/    

### HTTP RETURN

#### Error : return the error message
```Javascript
{
		"object":"message",
		"code":404,
		"type":"Ressource not found",
		"description":"caspar instance not found"}
```

#### Success : return the action description
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"caspar instance deleted"}
```
