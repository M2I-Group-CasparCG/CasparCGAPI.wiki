
[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  producerStreamAdd
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/producers/stream    

### BODY

#### PARAMS

> `name`
>
> `url`
>
#### EXAMPLE
```Javascript
{
		"name":"STREAM Producer 1",
		"url":"rtsp://184.72.239.149/vod/mp4:BigBuckBunny_115k.mov"
	}
```

### HTTP RETURN

#### Return the created producer instance
```Javascript
{
		"object":"Producer",
		"name":"STREAM Producer 1",
		"type":"NET",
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
		"medias":{}},
		"url":"rtsp://184.72.239.149/vod/mp4:BigBuckBunny_115k.mov"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  producerDecklinkAdd
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/producers/decklink    

### BODY

#### PARAMS

> `name`
>
> `decklinkId`
>
#### EXAMPLE
```Javascript
{
		"name":"DECKLINK 1",
		"decklinkId":4
	}
```

### HTTP RETURN

#### Return the created producer instance
```Javascript
{
		"object":"Producer",
		"name":"DECKLINK 1",
		"type":"DECKLINK",
		"id":2,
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
		"decklinkId":4,
		"embeddedAudio":null,
		"channelLayout":null,
		"latency":null,
		"bufferDepth":null}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  producerFileAdd
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/producers/file    

### BODY

#### PARAMS

> `name`
>
> `fileName`
>
> `playMode`
>
> `seek`
>
> `start`
>
> `length`
>
#### EXAMPLE
```Javascript
{
		"name":"FILE 1",
		"fileName":"GO1080P25",
		"playMode":"loop",
		"seek":null,
		"start":0,
		"length":null
	}
```

### HTTP RETURN

#### Return the created producer instance
```Javascript
{
		"object":"Producer",
		"name":"FILE 1",
		"type":"FILE",
		"id":3,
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
		"fileName":"itescia",
		"playMode":"loop",
		"seek":false,
		"start":0,
		"length":false}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  producerDdrAdd
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/producers/ddr    

### BODY

#### PARAMS

> `name`
>
> `autoplay`
>
#### EXAMPLE
```Javascript
{
		"name":"DDR 1",
		"autoplay":true
	}
```

### HTTP RETURN

#### Return the created producer instance
```Javascript
{
		"object":"Producer",
		"name":"DDR 1",
		"type":"DDR",
		"id":4,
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
		"autoPlay":true,
		"paused":true,
		"playlistLoop":false,
		"mediaLoop":false,
		"playlist":{
		"id":2,
		"name":"defaultPlaylist2",
		"list":[],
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
		"medias":{}}},
		"currentFileFrame":null,
		"totalFileFrame":null,
		"fileTime":-1,
		"formattedFileTime":null,
		"remainingTime":null,
		"formattedRemainingTime":null,
		"currentIndex":-1,
		"nextIndex":null,
		"currentMedia":null,
		"nextMedia":null,
		"lock":false,
		"initialized":false}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  producerStart
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/producers/`producerId`/start    

### BODY
> No body required

### HTTP RETURN

#### Error response
```Javascript
{
		"object":"message",
		"code":500,
		"type":"AMCP protocol error",
		"description":{
		"command":"PLAY 1-1 AMB loop",
		"returnCode":500,
		"returnMessage":"Error on tcp socket"}}
```

#### Succes response
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"producer started"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  producerStop
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/producers/`producerId`/stop/    

### BODY
> No body required

### HTTP RETURN

#### Success Response
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"producer stoped"}
```

#### Error response
```Javascript
{
		"object":"message",
		"code":500,
		"type":"AMCP protocol error",
		"description":{
		"command":"STOP 1-1",
		"returnCode":500,
		"returnMessage":"Error on tcp socket"}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  producerGet
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/producers/`producerId`    

### HTTP RETURN

#### Return : the requested producer instance
```Javascript
{
		"object":"Producer",
		"name":"FILE 1",
		"type":"FILE",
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
		"online":false,
		"socket":null,
		"xmlHandler":{
		"XMLStringParam":"/media/skg/DATA/DOCUMENTS/git/CasparCGAPI/utilities/API/caspar.config",
		"isFile":false},
		"casparVersion":"2.1.0.472 dc2e94b Beta 2",
		"casparPath":"/media/skg/DATA/SOFTWARE/CasparCG Server/",
		"channelsNb":3,
		"medias":{}},
		"fileName":"AMB",
		"playMode":"loop",
		"seek":false,
		"start":0,
		"length":false}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  producerGetAll
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/producers    

### HTTP RETURN

#### Return : an array containing all the producer instances
```Javascript
[[1,
		{
		"object":"Producer",
		"name":"FILE 1",
		"type":"FILE",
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
		"medias":{}},
		"fileName":"AMB",
		"playMode":"loop",
		"seek":false,
		"start":0,
		"length":false}],
		[2,
		{
		"object":"Producer",
		"name":"FILE 1",
		"type":"FILE",
		"id":2,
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
		"fileName":"GO1080P25",
		"playMode":"loop",
		"seek":false,
		"start":0,
		"length":false}]]
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  producerEdit
### HTTP Request
`PUT` | `apiUrl`/api/v1/caspars/`casparId`/producers/`producerId`    

### BODY

#### PARAMS

> `name`
>
#### EXAMPLE
```Javascript
{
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
		"name":"editedName"}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  producerDelete
### HTTP Request
`DELETE` | `apiUrl`/api/v1/caspars/`casparId`/producers/`producerId`    

### HTTP RETURN

#### Error message
```Javascript
{
		"object":"message",
		"code":500,
		"type":"AMCP protocol error",
		"description":{
		"command":"STOP 1-3",
		"returnCode":500,
		"returnMessage":"Error on tcp socket"}}
```

#### Succes message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"producer deleted"}
```
