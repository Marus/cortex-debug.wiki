# Basic SWO Output Configuration

Simple SWO ascii console, CPU running at 72MHz, SWO at 2MHz, SWO data comes from probe itself (eg. ST-LINK)
```json
"swoConfig":{
    "enabled":true,
    "source":"probe",
    "swoFrequency": 2000000,
    "cpuFrequency":72000000,
    "decoders": [
        {
            "port": 0,
            "type": "console",
            "label": "SWO output",
            "encoding":"ascii"
        }
    ]
}
```

## ARM basic config
This example expects [CMSIS](https://github.com/ARM-software/CMSIS_5) usage

Init 
```c
/* Select the SWO interface */
DBGMCU->CR &= DBGMCU_CR_TRACE_MODE_Msk;

/* Enable the TRACE interface */
DBGMCU->CR |= DBGMCU_CR_TRACE_IOEN;
```

Send character
```c
ITM_SendChar(character);
```

Note: Don't forget to properly configure SWO pin.

# Advanced Decoder Creation

# Output Graphing