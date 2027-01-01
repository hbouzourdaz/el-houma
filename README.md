# El Houma: packages, version 1.3.0

The buttons on https://hbouzourdaz.github.io/el-houma/#get download these and join them by themselves.

By hand: `ElHouma-android.apk` is one file. The others come in parts; take them all and join them in order.

Windows:

```bat
copy /b ElHouma-windows-x64.zip.001+ElHouma-windows-x64.zip.002 ElHouma-windows-x64.zip
```

macOS and Linux:

```bash
cat ElHouma-linux-x64.zip.00* > ElHouma-linux-x64.zip
```

`files.json` has the size and SHA-256 of each whole package.
