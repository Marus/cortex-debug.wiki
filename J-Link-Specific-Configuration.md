```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "cortex-debug",
            "request": "launch",
            "servertype": "jlink",
            "cwd": "${workspaceRoot}",
            "executable": "./firmware.elf",
            "name": "Debug (J-Link)",
            "device": "STM32F103RB",
            "interface": "swd",
            "ipAddress": null,
            "serialNumber": null,
        }
    ]
}
```

### `device`

Model number of your microcontroller.

### `rtos`

### `ipAddress`

If your J-Link probe is connected via Ethernet instead of USB you need to supply the IP Address for the probe in this configuration parameter.

### `serialNumber`

If you have multiple J-Link probes connected via USB then you can supply the serial number for the J-Link probe to use. If only one J-Link probe is connected this option can be omitted.

### `interface`

Select the debug connection type to your microcontroller. This can be either `"swd"` (the default) or `"jtag"`.