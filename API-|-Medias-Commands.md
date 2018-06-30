
[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  mediaGetAll
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/medias/    

### HTTP RETURN

#### Return : an array containing all the media instances available on the casparCG server
```Javascript
[["/AMB",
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
		"formattedSize":"6.45 Mo"}],
		["/CG1080I50",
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
		"formattedSize":"6.16 Mo"}],
		["/CG1080I50_A",
		{
		"id":3,
		"name":"CG1080I50_A",
		"label":"CG1080I50_A",
		"path":"",
		"fullPath":"/CG1080I50_A",
		"mediaType":"MOVIE",
		"size":10298115,
		"lastModification":20170413102937,
		"frameNumber":260,
		"frameRate":0.04,
		"duration":"00:00:10:10",
		"formattedSize":"10.3 Mo"}],
		["/GO1080P25",
		{
		"id":4,
		"name":"GO1080P25",
		"label":"GO1080P25",
		"path":"",
		"fullPath":"/GO1080P25",
		"mediaType":"MOVIE",
		"size":16694084,
		"lastModification":20170413102935,
		"frameNumber":445,
		"frameRate":0.04,
		"duration":"00:00:17:20",
		"formattedSize":"16.69 Mo"}],
		["/SPLIT",
		{
		"id":5,
		"name":"SPLIT",
		"label":"SPLIT",
		"path":"",
		"fullPath":"/SPLIT",
		"mediaType":"STILL",
		"size":6220854,
		"lastModification":20170413102937,
		"frameNumber":null,
		"frameRate":null,
		"duration":"00:00:00:aN",
		"formattedSize":"6.22 Mo"}],
		["/WIPE",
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
		"formattedSize":"1.27 Mo"}]]
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  mediaGet
### HTTP Request
`GET` | `apiUrl`/api/v1/caspars/`casparId`/medias/`mediaId`    

### HTTP RETURN

#### Return : the requested media
```Javascript
{
		"id":4,
		"name":"GO1080P25",
		"label":"GO1080P25",
		"path":"",
		"fullPath":"/GO1080P25",
		"mediaType":"MOVIE",
		"size":16694084,
		"lastModification":20170413102935,
		"frameNumber":445,
		"frameRate":0.04,
		"duration":"00:00:17:20",
		"formattedSize":"16.69 Mo"}
```

[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

***
##  mediaScan
### HTTP Request
`POST` | `apiUrl`/api/v1/caspars/`casparId`/medias/    

### BODY
> No body required

### HTTP RETURN

#### Succes : scan the medias on the server and return all the instances
```Javascript
[["/AMB",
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
		"formattedSize":"6.45 Mo"}],
		["/CG1080I50",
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
		"formattedSize":"6.16 Mo"}],
		["/CG1080I50_A",
		{
		"id":3,
		"name":"CG1080I50_A",
		"label":"CG1080I50_A",
		"path":"",
		"fullPath":"/CG1080I50_A",
		"mediaType":"MOVIE",
		"size":10298115,
		"lastModification":20170413102937,
		"frameNumber":260,
		"frameRate":0.04,
		"duration":"00:00:10:10",
		"formattedSize":"10.3 Mo"}],
		["/GO1080P25",
		{
		"id":4,
		"name":"GO1080P25",
		"label":"GO1080P25",
		"path":"",
		"fullPath":"/GO1080P25",
		"mediaType":"MOVIE",
		"size":16694084,
		"lastModification":20170413102935,
		"frameNumber":445,
		"frameRate":0.04,
		"duration":"00:00:17:20",
		"formattedSize":"16.69 Mo"}],
		["/SPLIT",
		{
		"id":5,
		"name":"SPLIT",
		"label":"SPLIT",
		"path":"",
		"fullPath":"/SPLIT",
		"mediaType":"STILL",
		"size":6220854,
		"lastModification":20170413102937,
		"frameNumber":null,
		"frameRate":null,
		"duration":"00:00:00:aN",
		"formattedSize":"6.22 Mo"}],
		["/WIPE",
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
		"formattedSize":"1.27 Mo"}]]
```
