[Return](https://github.com/M2I-Group-CasparCG/CasparCGAPI/wiki/API-%7C-Home)

A Socket.IO socket is open on the server in order to give all real time informations about the CasparCG server's state.

The port of the socket is `3001`.

The currently available keys are : 

| Key                | Desciption                            | trigger                          |
|--                  |--                                     |                                --|
|`casparAdd`         | return a caspar instance              | When an instance is created      |
|`casparEdit`        | return a caspar instance              | When an instance is edited       | 
|`casparDelete`      | return a caspar instance              | When an instance is deleted      | 
|                    |                                       |                                --|
|`producerAdd`       | return a producer instance            | When an instance is created      | 
|`producerEdit`      | return a producer instance            | When an instance is edited       | 
|`producerDelete`    | return a producer instance            | When an instance is deleted      | 
|                    |                                       |                                --|
|`consumerAdd`       | return a consumer instance            | When an instance is created      | 
|`consumerEdit`      | return a consumer instance            | When an instance is edited       | 
|`consumerDelete`    | return a consumer instance            | When an instance is deleted      | 
|                    |                                       |                                --|
|`channelEdit`       | return a channel instance             | When an instance is edited       | 
|                    |                                       | When an instance is edited       | 
|`layerAdd`          | return a layer instance               | When an instance is created      | 
|`layerEdit`         | return a layer instance               |                                --|
|`layerDelete`       | return a layer instance               |When an instance is deleted       | 
|                    |                                       |                                --|
|`ddrEdit`           | return a media player instance        | When an instance is edited (including time of the currently played media)  | 
|                    |                                       |                                --|
|`playlistEdit`      | return a playlist                     | When an instance is edited       | 

Thoses are the informations we needed toto developp our web interface. See [here](https://github.com/M2I-Group-CasparCG/ClydeUI) if you want to try it !

There are currently missing keys and we will add them progressivly. If you need to get a specific information over socket.IO, please send us a [feature request](https://github.com/M2I-Group-CasparCG/CasparCGAPI/issues/new).