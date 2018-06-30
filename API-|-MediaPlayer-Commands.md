
[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  ddrPlay
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/ddr/`ddrId`/play    

### BODY
> No body required

### HTTP RETURN

#### Succes message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Ddr play"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  ddrPause
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/ddr/`ddrId`/pause    

### BODY
> No body required

### HTTP RETURN

#### Succes message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Ddr pause"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  ddrNext
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/ddr/`ddrId`/next    

### BODY
> No body required

### HTTP RETURN

#### Succes message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Ddr next"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  ddrPrevious
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/ddr/`ddrId`/previous    

### BODY
> No body required

### HTTP RETURN

#### Error message
```Javascript
{
		"object":"message",
		"code":500,
		"type":"AMCP protocol error",
		"description":"ERROR : next index and current index are the same"}
```

#### Succes message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Ddr previous"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  ddrGetPlaylist
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/ddr/`ddrId`/playlist    

### HTTP RETURN

#### Return : the current playlist instance of the ddr
```Javascript
{
		"id":2,
		"name":"defaultPlaylist2",
		"list":[{
		"id":1,
		"name":"AMB",
		"label":"AMB",
		"path":"",
		"fullPath":"/AMB",
		"mediaType":"MOVIE",
		"size":6445960,
		"lastModification":20170413102935,
		"frameNumber":268,
		"frameRate":0.04,
		"duration":"00:00:10:18",
		"formattedSize":"6.45 Mo"},
		{
		"id":2,
		"name":"CG1080I50",
		"label":"CG1080I50",
		"path":"",
		"fullPath":"/CG1080I50",
		"mediaType":"MOVIE",
		"size":6159792,
		"lastModification":20170413102935,
		"frameNumber":264,
		"frameRate":0.04,
		"duration":"00:00:10:14",
		"formattedSize":"6.16 Mo"},
		{
		"id":6,
		"name":"WIPE",
		"label":"WIPE",
		"path":"",
		"fullPath":"/WIPE",
		"mediaType":"MOVIE",
		"size":1268784,
		"lastModification":20170413102935,
		"frameNumber":31,
		"frameRate":0.04,
		"duration":"00:00:01:06",
		"formattedSize":"1.27 Mo"}],
		"casparCommon":{
		"name":"auto Test",
		"id":1,
		"ipAddr":"127.0.0.1",
		"amcpPort":"5250",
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
##  ddrGetCurrentMedia
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/ddr/`ddrId`/file    

### HTTP RETURN

#### Succes : return the current playing media instance of the media player
```Javascript
{
		"id":1,
		"name":"AMB",
		"label":"AMB",
		"path":"",
		"fullPath":"/AMB",
		"mediaType":"MOVIE",
		"size":6445960,
		"lastModification":20170413102935,
		"frameNumber":268,
		"frameRate":0.04,
		"duration":"00:00:10:18",
		"formattedSize":"6.45 Mo"}
```
