
[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  playlistAdd
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/playlists    

### BODY

#### PARAMS

> `name`
>
#### EXAMPLE
```Javascript
{
		"name":"myPlaylist"
	}
```

### HTTP RETURN

#### Return : the created playlist instance
```Javascript
{
		"id":1,
		"name":"myPlaylist",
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
		"medias":{}}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  playlistGet
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/playlists/`playlistId`    

### HTTP RETURN

#### Return : the request playlist instance
```Javascript
{
		"id":1,
		"name":"myPlaylist",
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
		"medias":{}}}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  playlistsGetAll
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/playlists/    

### HTTP RETURN

#### Return : an array containing all the playlist instances
```Javascript
[[1,
		{
		"id":1,
		"name":"myPlaylist",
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
		"medias":{}}}],
		[2,
		{
		"id":2,
		"name":"myPlaylist",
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
		"medias":{}}}]]
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  playlistEdit
### HTTP Request
`PUT` | `apiUrl`/api/v1/caspars/`casparId`/playlists/`playlistId`    

### BODY

#### PARAMS

> `label`
>
#### EXAMPLE
```Javascript
{
		"label":"EditedPlaylistName"
	}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  playlistAddFile
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/playlists/`playlistId`/files/`fileId`    

### BODY

#### PARAMS

> `name`
>
#### EXAMPLE
```Javascript
{
		"name":"myPlaylist"
	}
```

### HTTP RETURN

#### Succes message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Media Added"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  playlistDeleteFile
### HTTP Request
`DELETE` | `apiUrl`/api/v1/caspars/`casparId`/playlists/`playlistId`/index/`playlistIndex`    

### HTTP RETURN

#### Success message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Media Removed"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  playlistDelete
### HTTP Request
`DELETE` | `apiUrl`/api/v1/caspars/`casparId`/playlists/`playlistId`    

### HTTP RETURN

#### Success message
```Javascript
{
		"object":"message",
		"code":202,
		"type":"Success",
		"description":"Playlist deleted"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  playlistsGetFiles
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/playlists/`playlistId`/files    

### HTTP RETURN

#### Return : an array containing all the media instances of the playlist
```Javascript
[{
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
		"formattedSize":"6.16 Mo"}]
```
