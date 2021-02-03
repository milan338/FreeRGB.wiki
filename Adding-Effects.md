Effects in FreeRGB as displayed to the user as clickable buttons in the `effects` menu.
Clicking on an effect button will send the underlying data of that effect to the [[currently selected device | Selecting Devices and Strips#Selecting Devices]], and optionally to the [[currently selected strip | Selecting Devices and Strips#Selecting Strips]] on this device if applicable.

## Initial Startup

Upon first startup of the application, the effects menu will be void of any effects.

## Adding Effects

Effects can be added using the `add effects`, which will always be present below all effect buttons in the effects menu.
Clicking this button will provide the user a popup dialogue where the effect can be setup.

### Effect Name

This is simply a user-readable name for the effect that will appear on the effect's button in the effects screen.

### Effect Payload

This is the data that will be sent to the device upon the effect being selected. How this data is formatted is governed by the [input type](#Input-Types) selected.

#### Input Types
- **Integer**: The payload will be converted into a byte, with each integer being separated by a comma. If one of these integers cannot be converted to a byte, i.e. it is less than 0 or greater than 255, then the effect data will not be sent to the device.
- **Integer-Char**: This is similar to the integer input where the comma-separated payload will be converted to a byte, however if on of the comma-separated inputs cannot be converted, it will instead be converted to a bytearray of its string values.
- **ArduRGB**: This input type is recommended for most users using the `ArduRGB framework`. It is an extension of the integer-char input type, however it additional message formatting is added to create a valid ArduRGB message.
- **String**: This input type does not separate inputs by commas, and instead treats the whole input as the entire payload. This payload is converted to a bytearray using the string literal of the payload provided.

### Effect Type

This controls what the user sees when clicking the button and how data is formatted.

For example, a `Direct Message` effect will simply send the effect's payload to the selected device based on the payload [input type](#Input-Types), without displaying anything to the user. A `Solid Colour` effect, however, will ignore anything in the effect's payload field and instead display a colour picker to the user, after which the data from the colour picker is formatted according to the user-selected [input type](#Input-Types) then sent to the selected device.

Effect types can easily be created using the `addon system`.