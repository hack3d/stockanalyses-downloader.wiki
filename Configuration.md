The configuration happens in the `config` file. A template is here `downloader\config.default`.
We have 2 sections `prod` and `path`. Sometime this has to be refactored.

### Prod settings
#### `type`=rest 
The setting `rest` is to get the data with a RESTful API. Setting `wss` is for websocket.

#### `exchange`=btfx
This setting is only required if you use the setting `type` with `wss`. All possible exchange can be found here.

#### `url`=http://localhost/api/v1/
Specify the url for stockanalyses-web RESTful API.

#### `username`=downloader
This setting is at the moment not used. Later we will be integrate an authentication for the stockanalyses-web api.

#### `password`=123456
Password for the user to authenticate at the stockanalyses-web api.

#### `rabbitmq_host`=localhost
Specify the host (fqdn, ip) for rabbitmq.