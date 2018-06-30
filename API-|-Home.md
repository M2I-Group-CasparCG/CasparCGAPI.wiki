###  Here you can find the differents endpoints the API provides. 

The commands pages are automatically generated from the postman collection we are working with. If you see any error or missing information, please use the issue section of the project to warn us about it. We will be glad to fix it.

The postman collection json file is available on the repository. [Check here to find it.](https://github.com/M2I-Group-CasparCG/CasparCGAPI/tree/skg/utilities/API)

If you want more informations about Postman, please visit the [website](https://www.getpostman.com/) of the software.

If you want more informations about the consumers and producers, please visit [casparCG's wiki](https://github.com/CasparCG/help/wiki)

#### The requests are regrouped by object type. The currently availables objects types are : 

| Object             | Description                                                 | 
| -----------------: |:-------------                                                |
| Capsar             | The casparCG server instance.                                | 
| Producer           | The casparCG sources (file, stream, video input, etc.)       |  
| Consumer           | The casparCG outputs (file, stream, video output, etc. )     |   
| Channel            | The channels of the CasparCG server                          |
| Layer              | Video layers which can be used on channels                   |
| Ddr                | Media Player (sub instance of Producer)                      |
| Playlist           | List of media used for the media players                     |
| Media              | Media file object                                            |


#### Some objects are generalization of more specific object :

| General Object     | Object       |  Description                                          | 
| -----------------: |:------------ | :------------                                         | 
|                    |              |                                            
| Producer           | DECKLINK     | Decklink video card input
|                    | FILE         | File on the casparCG drive
|                    | DDR          | Media player (uses CasparCG files command)
|                    | NET          | Streaming (rtsp, udp, etc)
|                    |              |
| Consumer           | SCREEN       | Screen window on the casparCG server
|                    | STREAM       | Streaming (rtmp, udp, etc)
|                    | FILE         | Recording into a file on the local casparCG server
|                    | DECKLINK     | Decklink video card output


# Commands

* [**Caspars Commands**](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Caspar-Commands)
  > Add, get, remove, edit, restart CasparCG servers. 
* [**Producers Commands**](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Producers-Commands)
  > Add, get, remove, edit, start, stop producers. 
* [**Consumers Commands**](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API%C2%A0%7C-Consumers-Commands)
  > Add, get, remove, edit, start, stop consumers. 
* [**Layers Commands**](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Layers-Commands)
  > Add, get, remove, edit, start, stop, resize, position layers. 
* [**Channels Commands**](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Channels-Commands)
  > Edit, get channels.
* [**MediaPlayer Commands**](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-MediaPlayer-Commands)
  > Play, pause, next, previous media players
* [**Playlist Commands**](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Playlist-Commands)
  > Add, edit, remove, add files to playlists
* [**Medias Commands**](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Medias-Commands)
  > Get and scan medias available on the server