# OpenBMC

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

