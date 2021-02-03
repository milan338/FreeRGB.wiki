## Selecting Devices

The `devices` button is located on the bottom-left corner of the window.

[[https://github.com/milan338/FreeRGB/blob/master/src/assets/icons/ico_devices.png]]

Clicking this button will present a menu populated with all [[devices that have been added | Adding and Forgetting Devices#Adding Devices]].
Selecting a device in this menu will initialise a connection with the device based on its `communication type`.
Based on the communication type, data may be received from the device during initialisation.

When a device is selected, all data generated as a result of the user clicking an `effect button` will be sent to this and only this device.

## Selecting Strips

Based on data received from a device, it may provide the option to select a `strip`. This may occur when one device registers multiple LED strips, for example. This button will appear adjacent to the devices button.

[[https://github.com/milan338/FreeRGB/blob/master/src/assets/icons/ico_strips.png]]

When a strip is selected, all data sent as a result of the user clicking an `effect button` will communicate to the device which strip to apply the effect to.