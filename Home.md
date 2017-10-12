# Eye Drop debug with a computer and a smartphone

## Smartphone
1 - Open the Android Wear app
/Screenshot_20170906-131322.png

2 - Open Android Wear **settings**
/Screenshot_20170906-131329 2.png

3 - Get the name of the smartwatch you need to debug
/Screenshot_20170906-131334 2.png

| Device Name | App Name (bottle color)|
|:--|:--|
| 7e6f | blue |
| 0409 | cyan |
| 0215 | red |

4 - Scroll down to **Debugging over Bluetooth** and click on **Device to Debug**
/Screenshot_20170906-131348.png

5 - Select which device you want to debug
/Screenshot_20170906-131355.png

6 - Open the **Terminal**

## Terminal
- Check which devices are connected:

```
adb devices
```

- Connect to the smartwatch via Bluetooth:

```
adb forward tcp:4444 localabstract:/adb-hub
adb connect 127.0.0.1:4444
```

If the smartwatch and the smartphone are connected via Bluetooth, you should see on the **Android Wear** application that the **Host** and the **Target** are connected.
/Screenshot_20170906-131348 2.png

- Start activity on device:

```
adb -s 127.0.0.1:4444 shell am start -n processing.test.[AppName]/.MainActivity
```

- Reboot the device:

```
adb -s 127.0.0.1:4444 reboot
```

## Path to the applications forlder
```
cd /Users/stella_speziali/Documents/Github/eye_drop/Processus/Processing/Final_apk
```
