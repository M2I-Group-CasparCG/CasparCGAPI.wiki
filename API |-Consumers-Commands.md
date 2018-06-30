
[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  consumerScreenAdd
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/consumers/screen    

### BODY

#### PARAMS

> `name`
>
> `channelId`
>
> `bufferDepth`
>
> `displayName`
>
#### EXAMPLE
```Javascript
{
		"name":"Test Screen",
		"channelId":1,
		"bufferDepth":null,
		"displayName":"Consumer 1 !"
	}
```

### HTTP RETURN

#### Return : the created consumer instance
```Javascript
{
		"object":"Consumer",
		"name":"Test Screen",
		"type":"SCREEN",
		"id":1,
		"channelId":1,
		"bufferDepth":4,
		"channelName":"Screen",
		"fullscreen":false,
		"running":false,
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
##  consumerStreamAdd
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/consumers/stream    

### BODY

#### PARAMS

> `name`
>
> `channelId`
>
> `host`
>
> `protocol`
>
> `port`
>
> `vcodec`
>
> `pictureWidth`
>
> `pictureHeight`
>
#### EXAMPLE
```Javascript
{
		"name":"Test File",
		"channelId":1,
		"host":"192.168.1.181",
		"protocol":"udp",
		"port":5004,
		"vcodec":"libx264",
		"pictureWidth":1920,
		"pictureHeight":1080
	}
```

### HTTP RETURN

#### Return : the created consumer instance
```Javascript
{
		"object":"Consumer",
		"name":"Test File",
		"type":"STREAM",
		"id":4,
		"channelId":1,
		"protocol":"udp",
		"host":"192.168.1.181",
		"port":5004,
		"vcodec":"libx264",
		"tune":"zerolatency",
		"preset":"ultrafast",
		"format":"mpegts",
		"pictureWidth":1920,
		"pictureHeight":1080,
		"crf":25,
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
##  consumerFileAdd
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/consumers/file    

### BODY

#### PARAMS

> `name`
>
> `channelId`
>
> `fileName`
>
> `filePath`
>
#### EXAMPLE
```Javascript
{
		"name":"Test File",
		"channelId":1,
		"fileName":"myFile.mov",
		"filePath":""
	}
```

### HTTP RETURN

#### Return : the created consumer instance
```Javascript
{
		"object":"Consumer",
		"name":"Test File",
		"type":"FILE",
		"id":3,
		"channelId":1,
		"fileName":"myFile.mov",
		"filePath":"",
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
##  consumerDecklinkAdd
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/consumers/decklink    

### BODY

#### PARAMS

> `name`
>
> `channelId`
>
> `bufferDepth`
>
> `decklinkId`
>
> `latency`
>
#### EXAMPLE
```Javascript
{
		"name":"Test Screen",
		"channelId":1,
		"bufferDepth":null,
		"decklinkId":4,
		"latency":null
	}
```

### HTTP RETURN

#### Return : the created consumer instance
```Javascript
{
		"object":"Consumer",
		"name":"Test Screen",
		"type":"DECKLINK",
		"id":2,
		"channelId":1,
		"decklinkId":4,
		"bufferDepth":5,
		"latency":"default",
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
##  consumerGet
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/consumers/`consumerId`    

### HTTP RETURN

#### Return the requested consumer
```Javascript
{
		"object":"Consumer",
		"name":"Test File",
		"type":"FILE",
		"id":3,
		"channelId":1,
		"fileName":"myFile.mov",
		"filePath":"",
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
		"online":false,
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
##  consumerEdit
### HTTP Request
`PUT` | `apiUrl`/api/v1/caspars/`casparId`/consumers/`consumerId`    

### BODY

#### PARAMS

> `name`
>
> `displayName`
>
#### EXAMPLE
```Javascript
{
		"name":"Screen Edited",
		"displayName":"Edited"
	}
```

### HTTP RETURN

#### Return message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":{
		"name":"Screen Edited",
		"displayName":"not found"}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  consumerDelete
### HTTP Request
`DELETE` | `apiUrl`/api/v1/caspars/`casparId`/consumers/`consumerId`    

### HTTP RETURN

#### Error message
```Javascript
{
		"object":"message",
		"code":500,
		"type":"AMCP protocol error",
		"description":{
		"command":"REMOVE 1 FILE  myFile.mov",
		"returnCode":500,
		"returnMessage":"Error on tcp socket"}}
```

#### Success response
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Consumer removed"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  consumerStart
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/consumers/`consumerId`/start    

### BODY
> No body required

### HTTP RETURN

#### Success response
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Consumer started"}
```

#### Error response
```Javascript
{
		"object":"message",
		"code":500,
		"type":"AMCP protocol error",
		"description":{
		"command":"ADD 1 SCREEN 2 name Test Screen-Screen",
		"returnCode":500,
		"returnMessage":"Error on tcp socket"}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  consumerStop
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/consumers/`consumerId`/stop    

### BODY
> No body required

### HTTP RETURN

#### Success response
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Consumer stoped"}
```

#### Error Response
```Javascript
{
		"object":"message",
		"code":500,
		"type":"AMCP protocol error",
		"description":{
		"command":"REMOVE 1 SCREEN 2",
		"returnCode":500,
		"returnMessage":"Error on tcp socket"}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  consumerGetAll
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/consumers/    

### HTTP RETURN

#### Return an array containing all the consumer instances
```Javascript
[[2,
		{
		"object":"Consumer",
		"name":"Test Screen",
		"type":"SCREEN",
		"id":2,
		"channelId":1,
		"bufferDepth":4,
		"channelName":"Screen",
		"fullscreen":false,
		"running":false,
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
		"online":false,
		"socket":null,
		"xmlHandler":{
		"XMLStringParam":"/media/skg/DATA/DOCUMENTS/git/CasparCGAPI/utilities/API/caspar.config",
		"isFile":false},
		"casparVersion":"2.1.0.472 dc2e94b Beta 2",
		"casparPath":"/media/skg/DATA/SOFTWARE/CasparCG Server/",
		"channelsNb":3,
		"medias":{}}}],
		[3,
		{
		"object":"Consumer",
		"name":"Test File",
		"type":"FILE",
		"id":3,
		"channelId":1,
		"fileName":"myFile.mov",
		"filePath":"",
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
		"online":false,
		"socket":null,
		"xmlHandler":{
		"XMLStringParam":"/media/skg/DATA/DOCUMENTS/git/CasparCGAPI/utilities/API/caspar.config",
		"isFile":false},
		"casparVersion":"2.1.0.472 dc2e94b Beta 2",
		"casparPath":"/media/skg/DATA/SOFTWARE/CasparCG Server/",
		"channelsNb":3,
		"medias":{}}}]]
```
