# Overview of blescanner-server V1

## DB
`device_logs` (端末ログを集積します)
|name|type|NULL|KEY|NOTE|
|---|---|---|---|---|
|id|INTEGER|NO|PRIMARY||
|gateway_name|INTEGER|NO||部屋に設置される検知器の名前|
|location|TEXT|||施設の名前(eg:上野美術館)|
|device_uuid|INTEGER|NO|   |検知された端末のUUID|
|device_name|TEXT|YES|   |検知された端末の名前|
|rssi|INT|YES|   |電波強度|
|scanned_time|DATETIME|NO|   |**スキャンをした**時刻|


## 取得出来るデータ群のサンプル(重複データは予め排除されます)
```
{
    "data": [
        {
            "id": 1,                                   // ログそのもののID
            "gateway_name": "exhibition_room_1",       // 設置する検知器の名前
            "location": "The Ueno Royal Museum",　　　　// 実験を行う場所 
            "device_uuid": "12:81:90:91:24",           // 端末のUUID
            "device_name": "taro_yamada_iPhone",       // 端末の名前
            "rssi": -100,　　　　　　　　　　　　　　　　　　// 電波強度
            "scanned_time": "2021-2-05T14:30:23"　　　　// 端末をスキャンした時刻
        },
        {
            "id": 2,
            "gateway_name": "exhibition_room_1",
            "location": "The Ueno Royal Museum",
            "device_uuid": "22:81:90:91:24",
            "device_name": "hanako_yamada_iPhone",
            "rssi": -100,
            "scanned_time": "2021-2-05T14:31:23"
        },
        {
            "id": 3,
            "gateway_name": "exhibition_room_2",
            "location": "The Ueno Royal Museum",
            "device_uuid": "12:81:90:91:24",
            "device_name": "shiro_tanaka_android",
            "rssi": -100,
            "scanned_time": "2021-2-05T14:32:25"
        },
        {
            "id": 4,
            "gateway_name": "exhibition_room_2",
            "location": "The Ueno Royal Museum",
            "device_uuid": "77:81:90:91:24",
            "device_name": "michiyo_ueda_android",
            "rssi": -100,
            "scanned_time": "2021-2-05T14:34:33"
        }
    ]
}
```
