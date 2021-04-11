This is a draft document to explore device description files.

### Goals

* Describe devices and their capabilities in JSON files.
* Simplify contribution of new device handlers without C++ knowledge.
* Cleanup many of the C++ device specific quirks to simplify the code base.
* Smooth transition: the device descriptions won't replace existing implementations in one big release, but rather will be used for a device when available.

### Device descriptions in other projects

SmartThings uses multiple groovy files which may contain one or more device descriptions.

https://github.com/bspranger/Xiaomi/blob/master/devicetypes/bspranger/xiaomi-aqara-button.src/xiaomi-aqara-button.groovy

Zigbee2MQTT has one large devices.js file.

https://github.com/Koenkk/zigbee-herdsman-converters/blob/master/devices.js

ZHA device handlers of the zigpy project.

https://github.com/zigpy/zha-device-handlers

### Directory structure

Since the amount of devices is expected to grow quickly, over time there will be hundreds of device descriptions. In order to be maintainable they need to be organized with the aim to prevent "monster" files. The current implementation uses one directory per vendor and one file per product:

```
devices/
    generic/
        items/
    ikea/
        motion-sensor.json
        button5-remote1.json
        button5-remote2.json
        e27_cws_opal_600lm_light.json
        gu10_ws_400lm_light.json
        kadrilj_blind.json
    philips/
        sml001_motion_sensor.json
        dimmer_switch.json
    sunricher/
        dimmer.json
```

This is similar to SmartThings device descriptions. The DDF files are rather small. Note that one file may contain one or multiple device descriptions. The REST-API plugin can load these files by traversing through the directory tree and even hot reload them when a file changes.

### JSON Capabilities file

The following example demonstrates some features and ideas. The structure is work in progress and will likely change in future versions.

#### Example IKEA KADRILJ roller blind

Source: [devices/ikea/kadrilj_blind.json](https://github.com/manup/deconz-rest-plugin/blob/device_descriptions/devices/ikea/kadrilj_blind.json)

```json
[
    {
        "schema": "devcap1.schema.json",
        "doc:path": "ikea/kadrilj_roller_blind.md",
        "doc:hdr": "KADRILJ roller blind",
        "manufacturer": "$MF_IKEA",
        "modelid": "KADRILJ roller blind",
        "product": "E1752-140",
        "status": "Bronze",
        "supportsMgmtBind": true,
        "sleeper": false,
        "subdevices": [
            {
                "type": "$TYPE_WINDOW_COVERING_DEVICE",
                "restapi": "/lights",
                "uuid": ["$address.ext", "0x01"],
                "items": [
                    {
                        "name": "state/lift",
                        "parse": {"cl": "0x0102", "at": "0x0008", "eval": "Item.val = Attr.val"}
                    },
                    {
                        "name": "state/open",
                        "parse": {"cl": "0x0102", "at": "0x0008", "eval": "Item.val = Attr.val < 100"}
                    },
                    {
                        "name": "state/reachable"
                    },
                    {
                        "name": "state/bri",
                        "description": "The lift state in earlier versions, use <code class=\"api-attribute\">lift</code> instead.",
                        "parse": {"cl": "0x0102", "at": "0x0008", "eval": "Item.val = Attr.val * 254 / 100"},
                        "deprecated": "2020-04-08"
                    },
                    {
                        "name": "state/on",
                        "description": "The open state in earlier versions, use <code class=\"api-attribute\">open</code> instead.",
                        "parse": {"cl": "0x0102", "at": "0x0008", "eval": "Item.val = Attr.val < 100"},
                        "deprecated": "2020-04-08"
                    }
                ],
                "commands": [
                    {"cmd": "lift", "fn": "windowCoveringLift", "ep": 1, "cl": "0x0102", "at": "0x0008", "eval": "100 - Item.val"},
                    {"cmd": "stop", "fn": "windowCoveringStop"},
                    {"cmd": "open", "fn": "windowCoveringOpen"},
                    {"cmd": "close", "fn": "windowCoveringClose"}
                ]
            }
        ]
    }
]
 
```

A device description is rather high level and only contains references to where data is located as well as commands which can be called. In contrast to other projects the implementation details are not exposed.

1. The **schema** key references the [JSON schema](https://json-schema.org/learn/getting-started-step-by-step.html) against which the device can be verified.
2. The outer array brackets `[ ]` are optional and are only required if multiple devices are defined in the file.
3. Some values are prefixed with `$`, like `$MF_IKEA`, these will be looked up and replaced by the actual values in the plugin. These keys might be defined in another JSON file or come from the ZCLDB.
4. The `uuid` field specifies the parts of which the `uniqueId` will be generated.
5. The `subdevices` array may hold one or more sub devices like lights and sensors.
6. The `items` array only contains items which are device specific but not common items like modelid or manufacturer name.

#### Validation

Each device description can be validated against a JSON schema to prevent errors. This further provides a way to specify versions of supported schemas.

#### Parsing Zigbee messages

The `parse` key references a function which can be specified to parse and transform an incoming APSDE-DATA.indication and derive the `ResourceItem` value from it. Often the generic parse function is sufficient for example the item `state/bri` is parameterized as

    "parse": {"fn": "zcl", "ep": 1, "cl": "0x0102", "at": "0x0008", "eval": "Item.val = Attr.val * 254 / 100"}

which means:

* Use the C++ parse function `zcl` (the `"fn": "zcl"` key is optional since it's the default if ommited);
* Whenever a ZCL read response or report command is received for:
  Endpoint 1, Cluster 0x0102, containing the attribute 0x0008;
* Parse the value and evaluate the expression `Item.val = Attr.val * 254 / 100` where `Item` and `Attr` are accessors to the `ResourceItem` and `deCONZ::ZclAttribute` within the Javascript engine. The result will be the new value of the `ResourceItem` and related events are fired automatically.

**Note:** Javascript expressions are evaluated via `QJSEngine`.

##### Simplify parsing

The `{"parse": { "fn": "zcl", ... }}` function can be applied in many cases but specialized functions for other cases like `{"parse": { "fn": "xiaomi:special", ... }}`, which can simplify certain tasks.

In some cases there are default parse functions for certain `ResoureItems` for which specifying a `parse` function can be omitted completely. Example: [generic/items/attr_modelid_item.json](https://github.com/manup/deconz-rest-plugin/blob/device_descriptions/devices/generic/items/attr_modelid_item.json)

#### Commands

Commands reference C++ functions which will be called via the REST-API. Similar to parsing ZCL values they can transform the values coming from the REST-API into values which fit the specific device, for example in order to reverse the lift value.

For some devices the standard functions don't fit and alternate commands can be specified to carry out the same task. For example the Xiaomi curtain motor uses non standard interface to change the `state/lift` value, here a

 `{"cmd": "lift", "fn": "xiaomiWindowCoveringLift", "ep": 1, "cl": "0x0102", "at": "0x0008", "eval": "100 - Item.val"}` could be specified.

For convenience simpler functions can be provided, for example the standard window covering lift function can be specified as:

`{"cmd": "lift", "fn": "windowCoveringLift", "eval": "Item.val"}` since often the {Endpoint, ClusterId, AttributeId} parameters can figured out automatically. In the example above the `windowCoveringStop` is such a case. The goal should be to figure out functions which need as little parameters as possible to keep the device description files as simple as possible.

### Button maps

For switches `state/buttonevent` refers to device specific clusters / attributes. The JSON button maps https://github.com/dresden-elektronik/deconz-rest-plugin/pull/3127 describe the transformations from `Zigbee --> state/buttonevent`. These button maps could be part of the device capabilities file itself to keep everything together.



### Examples

#### LifeControl MCLH-08 environment sensor

This sensor transports values for carbon monoxide and humidity in non standard ways within the temperature cluster.

```json

{
    "schema": "devcap1.schema.json",
    "manufacturer": "$MF_NEXTURN",
    "modelid": "VOC_Sensor",
    "product": "MCLH-08 environment sensor",
    "reporting": [
        ["report/5", 1, "0x0402", "0x0000", 1, 1800],
        ["report/5", 1, "0x0402", "0x0001", 1, 1800],
        ["report/5", 1, "0x0402", "0x0002", 1, 1800],
        ["report/5", 1, "0x0001", "0x0021", 5, 3600]
    ],
    "subdevices": [
        {
            "type": "$TYPE_TEMPERATURE_SENSOR",
            "uuid": [ "$address.ext", "01", "0402"],
            "items": [
                {
                    "name": "state/temperature",
                    "parse": ["parseGenericAttr/4", 1, "0x0402", "0x0000", "$raw + $config/offset"],
                },
                {
                    "name": "config/offset",
                    "default": 0,
                },
                {
                    "name": "state/battery",
                    "parse": ["parseGenericAttr/4", 1, "0x0001", "0x0021", "$raw"]
                }
            ]
        },
        {
            "type": "$TYPE_HUMIDITY_SENSOR",
            "uuid": [ "$address.ext", "01", "0405"],
            "items": [
                {
                    "name": "state/humidity",
                    "parse": ["parseGenericAttr/4", 1, "0x0402", "0x0001", "Math.min(Math.max(0, $raw + $config/offset), 10000)"],
                },
                {
                    "name": "config/offset",
                    "default": 0,
                }
            ],                
        },
        {
            "type": "$TYPE_CARBON_MONOXIDE_SENSOR",
            "uuid": [ "$address.ext", "01", "0500"],
            "items": [
                {
                    "name": "state/carbonmonoxide",
                    "parse": ["parseGenericAttr/4", 1, "0x0402", "0x0002", "$raw"],
                }
            ]
        }
    ]
}

```

#### Xiaomi

##### Vibration sensor DJT11LM

```
{"fn": "xiaomi:special", "at": <attribute id>: "idx": <tag/struct index>, "eval": <expression>}
```
Extracts the specified attribute from a Xiaomi special report and transforms it via expression.

The `awake` key describes events when the device is awake in the sense that commands can be send to it. For the Xiaomi sensor this is the case only after the hourly special report command is received. When the scheduler receives an `event/awake` it can transmit outstanding commands, for configuration or queries.

The `restapi` key determines on which REST-API endpoints a sub-device is available. It it also used to create LighNodes and SensorNodes for v1 compatibility.

The `fingerprint` object is used for SensorNodes to support the same internal logic as v1.

**Todo:** Cache the received raw device value, so that the value given by the REST-API can be written when device becomes awake if needed. Therefore items need to cache two values 'API value' and 'device value' and need to know the *sync direction* which can be `(api > dev | dev < api | api <-> dev)`.


```json

{
    "schema": "devcap1.schema.json",
    "doc:path": "xiaomi/aq_vibration_sensor.md",
    "doc:hdr": "Vibration sensor DJT11LM",
    "manufacturername": "$MF_LUMI",
    "modelid": "lumi.vibration.aq1",
    "product": "DJT11LM",
    "status": "Bronze",
    "sleeper": true,
    "md:known_issues": [ "xiaomi_known_issues1.md" ],
    "subdevices": [
        {
            "type": "$TYPE_VIBRATION_SENSOR",
            "restapi": "/sensors",
            "uuid": [ "$address.ext", "0x01", "0x0101"],
            "fingerprint": { "profile": "0x0104", "device": "0x000a", "endpoint": "0x01", "in": ["0x0101"] },
            "items": [
                {
                    "name": "attr/lastseen"
                },
                {
                    "name": "attr/manufacturername"
                },
                {
                    "name": "attr/modelid"
                },
                {
                    "name": "attr/name"
                },
                {
                    "name": "attr/swversion",
                    "read": {"cl": "0x0000", "at": "0x0006"},
                    "parse": {"cl": "0x0000", "at": "0x0006", "eval": "Item.val = Attr.val"}
                },
                {
                    "name": "attr/type"
                },
                {
                    "name": "attr/uniqueid"
                },
                {
                    "name": "config/on"
                },
                {
                    "name": "config/reachable"
                },
                {
                    "name": "config/pending"
                },
                {
                    "name": "config/battery",
                    "parse": {"fn": "xiaomi:special", "at": "0xff01", "idx": "0x01", "script": "xiaomi_battery.js"},
                    "awake": true
                },
                {
                    "name": "config/temperature",
                    "parse": {"fn": "xiaomi:special", "at": "0xff01", "idx": "0x03", "eval": "Item.val = Attr.val * 100"}
                },
                {
                    "name": "config/sensitivity",
                    "read": {"cl": "0x0000", "at": "0xff0d", "mf": "0x11F5"},
                    "parse": {"cl": "0x0000", "at": "0xff0d", "eval": "Item.val == 0 ? Item.val = Attr.val : Item.val"},
                    "write": {"cl": "0x0000", "at": "0xff0d",  "dt": "0x20", "mf": "0x11F5", "eval": "Item.val"},
                    "values": [
                        ["low", 21], ["medium", 11], ["high", 1]
                    ],
                    "default": 1
                },
                {
                    "name": "config/sensitivitymax",
                    "default": 21
                },
                {
                    "name": "state/orientation"
                },
                {
                    "name": "state/orientation_x",
                    "parse": {"cl": "0x0101", "at": "0x0508", "script": "aq1_vibration_sensor_orientation.js"}
                },
                {
                    "name": "state/orientation_y"
                },
                {
                    "name": "state/orientation_z"
                },
                {
                    "name": "state/tiltangle",
                    "parse": {"cl": "0x0101", "at": "0x0503", "eval": "Item.val = Attr.val"},
                    "default": 0
                },
                {
                    "name": "state/vibration",
                    "parse": {"cl": "0x0101", "at": "0x0055", "eval": "if (Attr.val == 1) { Item.val = true; }"},
                    "comment": "TODO durationDue needs to be a ResourceItem",
                    "default": false
                },
                {
                    "name": "state/vibrationstrength",
                    "parse": {"cl": "0x0101", "at": "0x0505", "eval": "Item.val = Attr.val >> 16"},
                    "default": 0
                },
                {
                    "name": "state/lastupdated"
                }
            ],
            "example": {
                "config": {
                    "battery": 95,
                    "on": true,
                    "pending": [],
                    "reachable": true,
                    "sensitivity": 1,
                    "sensitivitymax": 21,
                    "temperature": 2800
                },
                "lastseen": "2020-12-29T22:03Z",
                "manufacturername": "LUMI",
                "modelid": "lumi.vibration.aq1",
                "name": "Vibration Sensor",
                "state": {
                    "lastupdated": "2020-12-29T22:02:50.534",
                    "orientation": [
                        81, 1, 9
                    ],
                    "tiltangle": 84,
                    "vibration": false,
                    "vibrationstrength": 11
                },
                "swversion": "20180130",
                "type": "ZHAVibration",
                "uniqueid": "00:15:8d:00:02:af:95:f9-01-0101"
            }
        }
    ]
}

```

