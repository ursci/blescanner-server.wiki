# ble-scanner-server architecture
## API server
### 概要
**美術館のフロアの混雑度を計測したい(Calculate the congestion degree of the museum**

- 方法 → フロアの真ん中にRasberryPi(若しくはAndroid端末)を設置し、部屋にいる来客者のAndroid端末が発するBluetoothを検知し、フロアの混雑度を図る

Put the Android phone in front of the room(gateway) and detect the number of people by scanning the BLE advertisement.

- 何を取得したい? → フロアにいる人の数(混雑度)
              → 時間帯ごとのデータ(タイムラインは必要)?

Do we need a timeline for each floor?

### Device Log (Logs that sent from user's device and send to server via gateway)
#### Create new log (フロアに設定しているgatewayからサーバーにログを送る)
POST `/device_logs`

#### Get all logs (サーバーのDBからログを引っ張ってくる)
GET `/device_logs`

#### Get logs of particular gateway (フロアに置いているgatewayを指定しログを取る)
GET `/device_logs/gateway/{gateway_id}`

### Gateway (Andoroid Phone, Raspberry Pi)
#### Get list of gateways
GET `/gateway`

#### Get particular gateway
GET `/gateway/{gateway_id}`

#### Create new gateway
POST `/gateway`


### Room
#### Get list of rooms
GET `/room`

#### Create new room
POST `/room`

#### Get information of particular room
GET `/room/{room_id}`

#### Get gateway list of room
GET `/room/{room_id}/gateway`

### Timeline
#### Get timeline of all gateway
A GET `/gateway_timeline`

B GET `/timeline`

//If you create `gateway_timeline`, choose A

#### Get timeline of particular room
A GET `/gateway_timeline/{gateway_id}`

B GET `/timeline/{gateway_id}`

//If you create `gateway_timeline`, choose A

## DB
`device_logs` (deviceとは来客者の端末の事)
|name|type|NULL|KEY|NOTE|
|---|---|---|---|---|
|id|INTEGER|NO|PRIMARY||
|gateway_id|INTEGER|NO|FOREIGN|ID of the gateway which has been sent to|
|device_uuid|INTEGER|NO|   |ID of the device(お客様の端末のuuid)|
|device_name|TEXT|YES|   |   |
|rssi|REAL|YES|   |Or INTEGER|
|created_at|DATETIME|NO|   |If you use sqlite3, it's gonna be TEXT|
|updated_at|DATETIME|YES|   |   |
|deleted_at|DATETIME|YES|   |   |

`gateways`
|name|type|NULL|KEY|NOTE|
|---|---|---|---|---|
|id|INTEGER|NO|PRIMARY|   |
|name|TEXT|NO|   |   |
|room_id|INTEGER|NO|FOREIGN|Refers `room` ID|
|created_at|DATETIME|NO|   |   |
|updated_at|DATETIME|YES|   |   |
|deleted_at|DATETIME|YES|   |   |


`gateway_timelines` (It's gonna be redundant? Because we can get this with SQL)
|name|type|NULL|KEY|NOTE|
|---|---|---|---|---|
|id|INTEGER|NO|PRIMARY|   |
|gateway_id|INTEGER|NO|FOREIGN|Refers `gateway` ID|
|device_logs_id|INTEGER|NO|FOREIGN|Refers `device_logs` ID|
|created_at|DATETIME|NO|   |   |
|updated_at|DATETIME|YES|   |   |
|deleted_at|DATETIME|YES|   |   |


`rooms`
|name|type|NULL|KEY|NOTE|
|---|---|---|---|---|
|id|INTEGER|NO|PRIMARY|   |
|name|TEXT|NO|   |   |
|address|TEXT|NO|   |   |
|created_at|DATETIME|NO|   |   |
|updated_at|DATETIMR|YES|   |   |
|deleted_at|DATETIME|YES|   |   |

`admin_users` or `administrators` 
|name|type|NULL|KEY|NOTE|
|---|---|---|---|---|
|id|INTEGER|NO|PRIMARY|   |
|name|TEXT|NO|   |   |
|address|TEXT|NO|   |   |
|created_at|DATETIME|NO|   |   |
|updated_at|DATETIME|YES|   |   |
|deleted_at|DATETIME|YES|   |   |

`users` If only admin use this service, this is table is not necessary
|name|type|NULL|KEY|NOTE|
|---|---|---|---|---|
|id|INTEGER|NO|PRIMARY|   |
|is_admin|BOOL|NO||
|name|TEXT|NO|   |   |
|address|TEXT|NO|   |   |
|created_at|DATETIME|NO|   |   |
|updated_at|DATETIME|YES|   |   |
|deleted_at|DATETIME|YES|   |   |