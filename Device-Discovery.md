*The following page assumes knowledge of the Python programming language.*

After creating a [[communication interface | Communication Interface]], FreeRGB needs to be able to find and add devices using this type of communication.

This is the purpose of FreeRGB's device discovery.

## What is a Device Finder

A device finder is a module that gets device data by scanning some communication interface e.g serial and writes this data to JSON with data that can be used to communicate with this device later.

Device discovery comes in 3 parts:
- The base finder module that takes a data input and writes to Json. You shouldn't need to modify this.
- The communication finder. This extends the base finder and just uses its `addDevice` method to add device data. The communication finder handles all logic for device discovery.
- The device discovery screen. This is what the user sees, and is what calls your defined finders.

## Creating a Device Finder

### Creating the Module

You should place your device finders inside `src/ui/views/discovery/finders`.

A device finder is just a class that extends `BaseFinder`, simply acting as an interface for writing JSON data.
```python
from src.ui.views.discovery.finders.base_finder import BaseFinder
```

You can put whatever logic inside this class. Since you control how this object is created (more on this later), there aren't really any rules to follow.

To add a device, you just need to call `addDevice` with arguments:
- `name`: Text that is displayed on the device's button inside the device discovery menu.
- `type`: The [[button action method name | Communication Interface#Connector Method]] that gets board info through the communcation interface `src/ui/button_actions.py`.
- `port`: The 'port' used to tell the [[communication interface | Communication Interface]] where the device is located.

### Registering the Module

After creating the module, you'll need to add relevant calls to it.

Inside `src/ui/views/discovery/device_discovery.py`, you'll need to import your module. e.g.
```python
from src.ui.views.discovery.Ui_device_discovery import Ui_Form
# Add your import below this line
from src.ui.views.discovery.finders.my_new_finder import MyNewFinder
```

Then you need to create your finder object inside `findDevices`:
```python
def findDevices(self):
    # Clear cache
    JsonIO('devices.json').clearLayout('discovered_devices', 'devices')
    # Repopulate cache
    # Create your object below this line
    MyNewFinder()
    ...
```

That's it! Your finder will now be called whenever the user opens the device discovery menu, and *hopefully* they see the right devices.

## Examples

*This example is adapted from FreeRGB's [serial_finder](https://github.com/milan338/FreeRGB/blob/master/src/ui/views/discovery/finders/serial_finder.py).*

First of all, we need to import the base finder module. We'll also need to import other required modules.
```python
from src.ui.views.discovery.finders.base_finder import BaseFinder

from PyQt5.QtSerialPort import QSerialPortInfo
```
Here we're importing `QSerialPortInfo` as this provides us with data from serial devices.

Now we need to create our class that extends from `BaseFinder`.
```python
class SerialFinder(BaseFinder):
    def __init__(self):
        super().__init__()
```
We're still not done with our constructor. We now need to actually get the device data.
```python
        self.port_list = [
            serial_port for serial_port in QSerialPortInfo.availablePorts()]
```
In this example, we create a list the is populated with `PyQt5.QtSerialPort.QSerialPortInfo` objects.

After this, we need to iterate through this list and run any additional processing.
```python
        for port in self.port_list:
            self.port_name = (f'{port.portName()}\n\n'
                              f'{port.description()}\n'
                              f'Manufacturer: {port.manufacturer()}\n'
                              f'Product ID: {port.productIdentifier()}\n'
                              f'Vendor ID: {port.vendorIdentifier()}')
```
Here, we just want to give some additional device information to the user.
Remember that one of the parameters for adding a device is `name`, which is what the user sees.
We can just use `port.portName` in this example, however we want to give the user some more information about the device.
FreeRGB's buttons allow for multiple lines, so you can make the button's display text whatever you want.

After all processing is complete, it's time to add the device to JSON.
*Remember, this method call is still in the same iteration loop.*
```python
        for port in self.port_list:
            ...
            self.addDevice(self.port_name, 'connectSerial', port.portName())
```
In this method call, we pass `port_name` as the button display text.

We also provide the [[button action method name | Communication Interface#Connector Method]] `connectSerial`.

Finally, we provide `port.portName` as an identifier for the the device so the [[Communication Interface | Communication Interface]] knows what device to talk to.

We'll save this class in a module `src/ui/views/discovery/finders/serial_finder.py`

Finally, we need to call our finder inside the device discovery menu.
```python
# src/ui/views/discovery/device_discovery.py

from src.ui.views.discovery.Ui_device_discovery import Ui_Form
from src.ui.views.discovery.finders.serial_finder import SerialFinder

class DeviceDiscovery(QWidget):
    def __init__(self, *args, **kwargs):
        ...
        self.addDevices()

    def findDevices(self):
        # Clear cache
        JsonIO('devices.json').clearLayout('discovered_devices', 'devices')
        # Repopulate cache
        SerialFinder()
        ...
```
With that, our finder is complete!