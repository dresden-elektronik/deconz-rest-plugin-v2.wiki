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

Since the amount of devices grows quickly, there will be many device descriptions. In order to be maintainable  we need to organize these files and preferably prevent "monster" files.

Examples:

1. One file per vendor

```
devices/
     ikea.json
     philips.json
     xiaomi.json
```
This is tricky, since some files will become monsters rather quickly (just think of Xiaomi alone).

2. One folder per vendor and files per product or product category

```
devices/
    generic/
    ikea/
        motion-sensor.json
        button5-remote.json
        fyrtur-blind.json
    philips/
        motion-sensor.json
        dimmer-switch.json
    sunricher/
        dimmer.json
```

This is similar to SmartThings device descriptions. The files are rather small. Note that one file may contain one or multiple device descriptions. The REST-API plugin can load these files by traversing through the directory tree and even hot reload them when a file changes.

### JSON Capabilities file

This is an example which is more complex than it needs to be, in order to demonstrate some features and ideas. The structure is only a sketch and will likely change a lot.

#### Example IKEA KADRILJ roller blind

```json
[
    {
        "schema": "devcap1.schema.json",
        "manufacturer": "$MF_IKEA",
        "modelid": "KADRILJ roller blind",
        "reporting": [
            ["report/5", 1, "0x0102", "0x0008", 1, 1800],
            ["report/5", 1, "0x0001", "0x0021", 5, 3600]                    
        ],
        "subdevices": [
            {
                "type": "$TYPE_WINDOW_COVERING_DEVICE",
                "uuid": [ "$address.ext", "01"],
                "items": [
                  {
                      "name": "state/lift",
                      "parse": ["parseGenericAttr/4", 1, "0x0102", "0x0008", "$raw"],
                  },
                  {
                      "name": "state/open",
                      "parse": ["parseGenericAttr/4", 1, "0x0102", "0x0008", "$raw < 100"],
                  },
                  {
                      "name": "state/bri",
                      "parse": ["parseGenericAttr/4", 1, "0x0102", "0x0008", "$raw * 254 / 100"],
                      "deprecated": "2020-04-08"
                  },
                  {
                      "name": "state/on",
                      "parse": ["parseGenericAttr/4", 1, "0x0102", "0x0008", "$raw < 100"],
                      "deprecated": "2020-04-08"
                  },
                  {
                      "name": "state/battery",
                      "parse": ["parseGenericAttr/4", 1, "0x0001", "0x0021", "$raw"]
                  }
                ],
                "commands": [
                    ["lift", "windowCoveringLift/4", 1, "0x0102", "0x0008", "100 - $val"],
                    ["stop", "windowCoveringStop/0"],
                    ["open", "windowCoveringOpen/1", 0],
                    ["close", "windowCoveringClose/1", 100]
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

The `parse` key references a function which can be specified to parse and transform an incoming APSDE-DATA.indication and derive the `ResourceItem` value from it. Often the generic parse function is sufficient for example the item `state/bri` is parameterized as  ` ["parseGenericAttr/4", 1, "0x0102", "0x0008", "$raw * 254 /100"]` which means:

* Use the C++ function `parseGenericAttr/4`;
* Whenever a ZCL read or report command is received for:
  Endpoint 1, Cluster 0x0102, containing the attribute 0x0008;
* Parse the value and evaluate the expression `$raw * 254 /100` where `$raw` is replaced with the received raw value. The result will be the new value of the `ResourceItem` related events will be fired automatically.

**Note:** The `/4` arity is given so that the parser can verify the number of arguments and do other fancy stuff — this was borrowed from Erlang.

For items like `RAttrModelId` and `RAttrManufacturerName` these definitions are generated automatically, but can be overwritten if needed. For example `state/battery` is device depended.

When loading the device capabilities file, the {Endpoint, ClusterId, AttributeId, ManufacturerCode = 0x0000} will be set as members within the `ResourceItem`.

**Note:** Math expressions are evaluated via `QJSEngine`.

##### Simplify parsing

The `parseGenericAttr/4` function can be applied in many cases but we should also introduce simpler functions for common cases like `"parse": ["parseWindowCoveringLift/1", "$raw"]` , since the remaining parameters can be figured out by the plugin.

We may provide default parse function for certain `ResoureItems` in that case specifying a `parse` function can be omitted completely.

#### Commands

Commands reference C++ functions which will be called via the REST-API. Similar to parsing ZCL values they can transform the values coming from the REST-API into values which fit the specific device, for example in order to reverse the lift value.

For some devices the standard functions don't fit and alternate commands can be specified to carry out the same task. For example the Xiaomi curtain motor uses non standard interface to change the `state/lift` value, here a

 `["lift", "xiaomiWindowCoveringLift/4", 1, "0x0102", "0x0008", "100 - $val"]` could be specified.

For convenience simpler functions can be provided, for example the standard window covering lift function can be specified as:

`["lift", "windowCoveringLift/1", "$val"]`  since in most cases the {Endpoint, ClusterId, AttributeId} parameters can figured out automatically. In the example above the `windowCoveringStop/0` is such a case. The goal should be to figure out functions which need as little parameters as possible to keep the device description files as simple as possible.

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
["parseXiaomiSpecialAttr/4", "tag", "struct index", "datatype", "expression"]
```
Extracts the specified attribute from a Xiaomi special report and transforms it via expression.

```
["parseXiaomiVibration/0"],
```

Extracts the orientation of the sensor from the door lock cluster report attribute 0x0508. The extra function is needed since the math can't be done in QJSEngine, which doesn't support integer arithmetic via `BigInt` that is needed for some operations on the 48-bit tild attribute.

The `awake` array describes events when the device is awake in the sense that commands can be send to it. For the Xiaomi sensor this is the case only after the hourly special report command is received. When the scheduler receives an `event/awake` it can transmit outstanding commands, for configuration or queries.

The `restapi` key determines on which REST-API endpoints a sub-device is available. It it also used to create LighNodes and SensorNodes for v1 compatibility.

The `fingerprint` object is used for SensorNodes to support the same internal logic as v1.

**Todo:** Cache the received raw device value, so that the value given by the REST-API can be written when device becomes awake if needed. Therefore items need to cache two values 'API value' and 'device value' and need to know the *sync direction* which can be `(api > dev | dev < api | api <-> dev)`.


```json

{
    "schema": "devcap1.schema.json",
    "manufacturer": "$MF_LUMI",
    "modelid": "lumi.vibration.aq1",
    "product": "DJT11LM",
    "awake": [
        ["received/3", 1, "0x0000", "0xff01"]
    ],
    "subdevices": [
        {
            "type": "$TYPE_VIBRATION_SENSOR",
            "restapi": "/sensors",
            "uuid": [ "$address.ext", "0x01", "0x0101"],
            "fingerprint": { "profile": "0x0104", "device": "0x000a", "endpoint": "0x01", "in": ["0x0101"] },
            "items": [
                {
                    "name": "config/battery",
                    "parse": ["parseXiaomiSpecialAttr/4", "0x01", "0x02", "0x21", "$raw"],
                    "awake": true
                },
                {
                    "name": "config/temperature",
                    "parse": ["parseXiaomiSpecialAttr/4", "0x03", "0x00", "0x28", "$raw"]
                },
                {
                    "name": "config/sensitivity",
                    "parse": ["parseGenericAttr/4", 1, "0x0000", "0xff0d", "$old == 0 ? $raw : $old"],
                    "write": ["writeGenericZclAttr/6", 1, "0x0000", "0xff0d", "0x20", "0x11F5", "$raw"]
                },
                {
                    "name": "config/sensitivitymax",
                    "default": 21
                },
                {
                    "name": "state/orientation_x",
                    "parse": ["parseXiaomiVibration/0"]
                },
                {
                    "name": "state/orientation_y",
                    "parse": ["parseXiaomiVibration/0"]
                },
                {
                    "name": "state/orientation_z",
                    "parse": ["parseXiaomiVibration/0"]
                },
                {
                    "name": "state/tiltangle",
                    "parse": ["parseGenericAttr/4", 1, "0x0101", "0x0503", "$raw"],
                    "default": 0
                },
                {
                    "name": "state/vibration",
                    "parse": ["parseGenericAttr/4", 1, "0x0101", "0x0055", "$raw == 0x0001"],
                    "default": false
                },
                {
                    "name": "state/vibrationstrength",
                    "parse": ["parseGenericAttr/4", 1, "0x0101", "0x0505", "$raw >> 16"],
                    "default": 0
                }
            ]
        }
    ]
}

```

