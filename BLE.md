Bluetooth appearance values:

* https://specificationrefs.bluetooth.com/assigned-values/Appearance%20Values.pdf

Defines:

```
-DCONFIG_BT_DEVICE_NAME=\"SUPERPINECIL\" \
-DCONFIG_BT_DEVICE_APPEARANCE=102 \
```

When redefining BT_GATT_CHARACTERISTIC BLE needs re-pairing. It's better to leave BLE device unpaired.