# OpenBMC


## D-Bus and Object Mapper

<details>
<summary> D-Bus </summary>
* **Service**: a daemon attached to dbus  
  `busctl tree xyz.openbmc_project.PSUDiscreteSensor`
* **Object path**: 
  ```
  $ busctl tree xyz.openbmc_project.PSUDiscreteSensor
  `-/xyz
    `-/xyz/openbmc_project
      `-/xyz/openbmc_project/State
        `-/xyz/openbmc_project/State/Decorator
          |-/xyz/openbmc_project/State/Decorator/psu1_AC_Lost
          |-/xyz/openbmc_project/State/Decorator/psu1_PWR_Detect
          |-/xyz/openbmc_project/State/Decorator/psu1_Presence
          |-/xyz/openbmc_project/State/Decorator/psu2_AC_Lost
          |-/xyz/openbmc_project/State/Decorator/psu2_PWR_Detect
          `-/xyz/openbmc_project/State/Decorator/psu2_Presence
  ```
* **Interface**:
  * property
  * method
  * signal
  ```
  $ busctl introspect xyz.openbmc_project.PSUDiscreteSensor /xyz/openbmc_project/State/Decorator/psu1_AC_Lost
  NAME                                                  TYPE      SIGNATURE RESULT/VALUE FLAGS
  org.freedesktop.DBus.Introspectable                   interface -         -            -
  .Introspect                                           method    -         s            -
  org.freedesktop.DBus.Peer                             interface -         -            -
  .GetMachineId                                         method    -         s            -
  .Ping                                                 method    -         -            -
  org.freedesktop.DBus.Properties                       interface -         -            -
  .Get                                                  method    ss        v            -
  .GetAll                                               method    s         a{sv}        -
  .Set                                                  method    ssv       -            -
  .PropertiesChanged                                    signal    sa{sv}as  -            -
  xyz.openbmc_project.State.Decorator.OperationalStatus interface -         -            -
  .Present                                              property  b         false        emits-change
  ```
</details>

### Object Mapper
This contains the mapper, which assists in finding things on D-Bus.

**GetObject**
This will find out the specific service and its interface of Object Path.

```
$ dbus-send --system --print-reply \
--dest=xyz.openbmc_project.ObjectMapper \
/xyz/openbmc_project/object_mapper \
xyz.openbmc_project.ObjectMapper.GetObject \
string:"/xyz/openbmc_project/sensors/temperature/blueplate_temp1" array:string:

method return time=1697053762.259109 sender=:1.21 -> destination=:1.17922 serial=4608 reply_serial=2
   array [
      dict entry(
         string "xyz.openbmc_project.Hwmon-5a446562b1a2e55ef11da905907088a187a66b71eb7a1f29187594c05bb8fd9a.Hwmon1"
         array [
            string "org.freedesktop.DBus.Introspectable"
            string "org.freedesktop.DBus.Peer"
            string "org.freedesktop.DBus.Properties"
            string "xyz.openbmc_project.Sensor.Threshold.Critical"
            string "xyz.openbmc_project.Sensor.Threshold.Warning"
            string "xyz.openbmc_project.Sensor.Value"
            string "xyz.openbmc_project.State.Decorator.OperationalStatus"
         ]
      )
      dict entry(
         string "xyz.openbmc_project.ObjectMapper"
         array [
            string "org.freedesktop.DBus.Introspectable"
            string "org.freedesktop.DBus.Peer"
            string "org.freedesktop.DBus.Properties"
         ]
      )
   ]
```

## [Phosphor Inventory Manager](https://github.com/openbmc/phosphor-inventory-manager/blob/master/README.md#phosphor-inventory-manager-pim)
ACI does not use entity manager, but using PIM.

We cannot build Entity-manager and PIM at the same time because we will get errors.

Notice 2: Entify-manager provide a Notify method just like PIM but which is not work for now.(ref:[Add xyz.openbmc_project.Inventory.Manager](https://github.com/openbmc/entity-manager/commit/fd1264a1b97b6395676751b6895558040e2c70af#diff-90a8e7d42c7a710d710ba5986fc83f92))

Use case example PIM:
```bash
$ busctl introspect xyz.openbmc_project.Inventory.Manager /xyz/openbmc_project/inventory/system/chassis/motherboard
NAME                                          TYPE      SIGNATURE RESULT/VALUE                             FLAGS
xyz.openbmc_project.Inventory.Decorator.Asset interface -         -                                        -
.BuildDate                                    property  s         "20180409"                               emits-change writable
.Manufacturer                                 property  s         "BoardManufacturer"                      emits-change writable
.Model                                        property  s         "AST2600EVB"                             emits-change writable
.PartNumber                                   property  s         "PN0004"                                 emits-change writable
.SerialNumber                                 property  s         "SN0004"                                 emits-change writable
.SparePartNumber                              property  s         ""                                       emits-change writable
.SubModel                                     property  s         ""                                       emits-change writable
```

We can add some properties in D-Bus by PIM by following use cases:
* Build time:
  * PIM will load YAML file to generate files to support different events and D-Bus interfaces.
    * How to configure
      * add a bb and YAML
* Initial time:
  * Load the files from `/var/lib/phosphor-inventory-manager/` to populate events/properties on D-Bus.
* Running time:
  * support D-Bus Notify method or D-Bus signals to create/update D-Bus interface and backup to file with Json format.
  * Notice: PIM won't do any things if application update D-Bus property directly




## IPMI

<details>
<summary> IPMI Channel Configuration</summary>
recipes-phosphor/ipmi/phosphor-ipmi-config/channel_config.json  

```
{
  "0": {
    "name": "Ipmb",
    "is_valid": true,
    "active_sessions": 0,
    "channel_info": {
      "medium_type": "ipmb",
      "protocol_type": "ipmb-1.0",
      "session_supported": "session-less",
      "is_ipmi": true
    }
  },
  "1": {
    "name": "eth0",
    "is_valid": true,
    "active_sessions": 0,
    "channel_info": {
      "medium_type": "lan-802.3",
      "protocol_type": "ipmb-1.0",
      "session_supported": "multi-session",
      "is_ipmi": true
    }
  },
  "2": {
    "name": "usb0",
    "is_valid": true,
    "active_sessions": 0,
    "channel_info": {
      "medium_type": "lan-802.3",
      "protocol_type": "ipmb-1.0",
      "session_supported": "multi-session",
      "is_ipmi": true
    }
  },
  "3": {
    "name": "eth1",
    "is_valid": true,
    "active_sessions": 0,
    "channel_info": {
      "medium_type": "lan-802.3",
      "protocol_type": "ipmb-1.0",
      "session_supported": "multi-session",
      "is_ipmi": true
    }
  },
  "4": {
    "name": "ttyS2",
    "is_valid": true,
    "active_sessions": 0,
    "channel_info": {
      "medium_type": "serial",
      "protocol_type": "ipmb-1.0",
      "session_supported": "single-session",
      "is_ipmi": true
    }
  },
  "5" : {
    "name" : "RESERVED",
    "is_valid" : false,
    "active_sessions" : 0,
    "channel_info" : {
      "medium_type" : "reserved",
      "protocol_type" : "na",
      "session_supported" : "session-less",
      "is_ipmi" : true
    }
  },
  "6" : {
    "name" : "RESERVED",
    "is_valid" : false,
    "active_sessions" : 0,
    "channel_info" : {
      "medium_type" : "reserved",
      "protocol_type" : "na",
      "session_supported" : "session-less",
      "is_ipmi" : true
    }
  },
  "7" : {
    "name" : "RESERVED",
    "is_valid" : false,
    "active_sessions" : 0,
    "channel_info" : {
      "medium_type" : "reserved",
      "protocol_type" : "na",
      "session_supported" : "session-less",
      "is_ipmi" : true
    }
  },
  "8": {
    "name": "INTRABMC",
    "is_valid": true,
    "active_sessions": 0,
    "channel_info": {
      "medium_type": "oem",
      "protocol_type": "oem",
      "session_supported": "session-less",
      "is_ipmi": true
    }
  },
  "9" : {
    "name" : "RESERVED",
    "is_valid" : false,
    "active_sessions" : 0,
    "channel_info" : {
      "medium_type" : "reserved",
      "protocol_type" : "na",
      "session_supported" : "session-less",
      "is_ipmi" : true
    }
  },
  "10" : {
    "name" : "RESERVED",
    "is_valid" : false,
    "active_sessions" : 0,
    "channel_info" : {
      "medium_type" : "reserved",
      "protocol_type" : "na",
      "session_supported" : "session-less",
      "is_ipmi" : true
    }
  },
  "11" : {
    "name" : "RESERVED",
    "is_valid" : false,
    "active_sessions" : 0,
    "channel_info" : {
      "medium_type" : "reserved",
      "protocol_type" : "na",
      "session_supported" : "session-less",
      "is_ipmi" : true
    }
  },
  "12" : {
    "name" : "RESERVED",
    "is_valid" : false,
    "active_sessions" : 0,
    "channel_info" : {
      "medium_type" : "reserved",
      "protocol_type" : "na",
      "session_supported" : "session-less",
      "is_ipmi" : true
    }
  },
  "13" : {
    "name" : "RESERVED",
    "is_valid" : false,
    "active_sessions" : 0,
    "channel_info" : {
      "medium_type" : "reserved",
      "protocol_type" : "na",
      "session_supported" : "session-less",
      "is_ipmi" : true
    }
  },
  "14": {
    "name": "SELF",
    "is_valid": false,
    "active_sessions": 0,
    "channel_info": {
      "medium_type": "ipmb",
      "protocol_type": "ipmb-1.0",
      "session_supported": "session-less",
      "is_ipmi": true
    }
  },
  "15": {
    "name": "ipmi_kcs1",
    "is_valid": true,
    "active_sessions": 0,
    "channel_info": {
      "medium_type": "system-interface",
      "protocol_type": "kcs",
      "session_supported": "session-less",
      "is_ipmi": true
    }
  }
}
```
</details>

### IPMB
* https://blog.csdn.net/MTzhang_22/article/details/118655733  
```
ME_CMD_RECOVER="1 0x2e 0 0xdf 4 0x57 0x01 0x00 0x01
busctl call xyz.openbmc_project.Ipmi.Channel.Ipmb \
            /xyz/openbmc_project/Ipmi/Channel/Ipmb \
            org.openbmc.Ipmb \
            sendRequest \
            $ME_CMD_RECOVER
```

### FRU

#### Configuration

* `phosphor-ipmi-fru_git.bb`
  * IPMI FRU mapping to D-Bus 
  * Extra properties mapping to D-Bus
* `phosphor-ipmi-host_git.bb`
  * D-Bus mapping to IPMI FRU




# Yocto

<details>
<summary> devtool </summary>

### To create a local copy of recipe's code and build with it:
`devtool modify <recipe>`  
`cd build/workspace/sources/<recipe>`  # And make changes  
`bitbake obmc-phosphor-image`  # Build with local changes  

### After development finished, reset the recipe to ignore local changes:
`devtool reset <recipe>`

### Example for using devtool
`devtool modify phosphor-ipmi-host`  
`cd workspace/sources/phosphor-ipmi-host`  
<modify code>  
`git commit -m "update"`  
`git format-patch -n HEAD~`  
#### Generate 0001-add-self-test.patch  
`cp 0001-udpate.patch ../../../../../meta-amd/recipes-phosphor/ipmi/phosphor-ipmi-host/`  
`add to  meta-amd/recipes-phosphor/ipmi/phosphor-ipmi-host_%.bbappend`  
`devtool reset phosphor-ipmi-host`  

</details>


