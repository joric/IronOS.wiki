Welcome to the IronOS wiki!

Bluetooth appearance values:

* https://specificationrefs.bluetooth.com/assigned-values/Appearance%20Values.pdf

Defines (833 is Heart Rate Sensor, same as thermometer, OS doesn't have that many icons as figures):

```
-DCONFIG_BT_DEVICE_NAME=\"SUPERPINECIL\" \
-DCONFIG_BT_DEVICE_APPEARANCE=833 \
```

When redefining BT_GATT_CHARACTERISTIC, LE explorer needs re-pairing to show new data. It's better to leave BLE device unpaired.

Merging test_slow_i2c kind of helped for the screen (mostly), but I'm still getting either reboots or USB init every few seconds.