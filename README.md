# How to Build `mepb10-patched-v28.apk` from `mepb10.apk`

Chinese version: [README.zh-CN.md](/Users/manjiang/Downloads/casio/README.zh-CN.md)

This document describes the patching process, not the installation process.

The goal is to turn CASIO's old `mepb10.apk` into a patched APK that behaves better on newer Android devices:

- Output file: `mepb10-patched-v28.apk`
- Main goals:
  - remove the system warning that the app was built for an older Android version
  - fix compatibility issues caused by legacy external storage paths
  - fix the hardcoded legacy Bluetooth settings entry inside the app

## Files in This Directory

- `mepb10.apk`
  - original APK
- `mepb10-patched.apk`
  - early test build
- `mepb10-patched-v28.apk`
  - final patched build

## Original Issues

After decoding and inspecting `mepb10.apk`, these were the important findings:

1. It is a pure Java APK with no `lib/*.so` native libraries, so it is suitable for minimal compatibility patching.
2. The original package does not declare a modern `targetSdkVersion`, so newer Android versions treat it as targeting an outdated platform.
3. The app relies on legacy external storage paths.
4. The Bluetooth settings entry inside the app is hardcoded to an old system class name.

Because of that, the practical strategy is not to rewrite the whole app. The strategy is:

1. decode the APK
2. patch manifest, resources, and smali
3. rebuild
4. re-sign

## Required Tools

Minimum tools:

- Java
- `apktool`
- `jarsigner`
- `keytool`

On macOS, you can verify them with:

```bash
java -version
which jarsigner
which keytool
```

Download `apktool`:

```bash
curl -L -o /tmp/apktool.jar https://github.com/iBotPeaches/Apktool/releases/download/v2.11.1/apktool_2.11.1.jar
```

## Step 1: Decode the APK

Run this in the current directory:

```bash
java -jar /tmp/apktool.jar d -f -o /tmp/mepb10_decoded mepb10.apk
```

After decoding, the main files to patch are:

- `/tmp/mepb10_decoded/AndroidManifest.xml`
- `/tmp/mepb10_decoded/apktool.yml`
- `/tmp/mepb10_decoded/res/xml/setting_pref.xml`
- `/tmp/mepb10_decoded/smali/co/jp/casio/vp/mepb10/a.smali`

## Step 2: Change `targetSdkVersion`

### What to change

Patch both:

1. `AndroidManifest.xml`
2. `apktool.yml`

### Target value

Set `targetSdkVersion` to `28`.

Reason:

- `24` was tested first; the app installed and opened, but the system still showed the "built for an older Android version" warning
- after changing it to `28`, that warning disappeared
- it was intentionally not raised to `31+`, to avoid Android 12+ Bluetooth permission model changes introducing more compatibility work

### Example

`AndroidManifest.xml`:

```xml
<uses-sdk android:minSdkVersion="10" android:targetSdkVersion="28"/>
```

`apktool.yml`:

```yaml
sdkInfo:
  minSdkVersion: 10
  targetSdkVersion: 28
```

## Step 3: Remove Legacy External Storage Dependency

The original app writes data into old external storage locations. On newer Android versions, that often causes compatibility problems.

File to patch:

- `smali/co/jp/casio/vp/mepb10/a.smali`

### Logic to change

Patch this method:

```smali
.method public static b(Landroid/content/Context;)Ljava/lang/String;
```

Instead of constructing a legacy external storage path, change it so it returns:

- `Context.getFilesDir().getPath()`

That moves history, pairing data, crash logs, and similar files into the app-private storage directory.

### Patch this method too

```smali
.method public static b()Z
```

Originally it checked whether external storage was mounted.  
In the patched version it should simply return `true`:

```smali
.method public static b()Z
    .locals 1

    const/4 v0, 0x1

    return v0
.end method
```

That avoids keeping external storage state as a hard requirement for later code paths.

## Step 4: Fix the Bluetooth Settings Entry

File to patch:

- `/tmp/mepb10_decoded/res/xml/setting_pref.xml`

The original app hardcodes an old system class:

```xml
<intent android:targetPackage="com.android.settings"
        android:action="android.settings.BLUETOOTH_SETTINGS"
        android:targetClass="com.android.settings.bluetooth.BluetoothSettings" />
```

Change it to the standard system action only:

```xml
<intent android:action="android.settings.BLUETOOTH_SETTINGS" />
```

That lets the system route to the correct Bluetooth settings screen on modern devices.

## Step 5: Remove the Old Storage Permission

The original `AndroidManifest.xml` contains:

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
```

Since data is moved into app-private storage, this permission is no longer needed and can be removed.

Permissions kept in the patched build:

- `android.permission.INTERNET`
- `android.permission.BLUETOOTH`
- `android.permission.BLUETOOTH_ADMIN`

## Step 6: Bump the Version

To avoid confusion with earlier patched builds, it is useful to raise the version in `apktool.yml`:

```yaml
versionInfo:
  versionCode: 3
  versionName: 1.1.1-p28
```

That makes test installation and replacement easier.

## Step 7: Rebuild

Run:

```bash
java -jar /tmp/apktool.jar b /tmp/mepb10_decoded -o /Users/manjiang/Downloads/casio/mepb10-patched-v28.apk
```

If it succeeds, the output will be:

- `mepb10-patched-v28.apk`

## Step 8: Sign the APK

The rebuilt APK must be signed before installation.

If you already have a debug keystore:

```bash
jarsigner \
  -keystore ~/.android/debug.keystore \
  -storepass android \
  -keypass android \
  /Users/manjiang/Downloads/casio/mepb10-patched-v28.apk \
  androiddebugkey
```

If you do not have `~/.android/debug.keystore`, create one:

```bash
keytool -genkeypair -v \
  -keystore ~/.android/debug.keystore \
  -storepass android \
  -alias androiddebugkey \
  -keypass android \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -dname "CN=Android Debug,O=Android,C=US"
```

## Step 9: Verify the Result

### 1. Verify the signature

```bash
jarsigner -verify -certs /Users/manjiang/Downloads/casio/mepb10-patched-v28.apk
```

### 2. Verify the patched configuration

Important checks:

- target SDK is `28`
- version was bumped
- `WRITE_EXTERNAL_STORAGE` is gone

A simple way is to decode the output again:

```bash
java -jar /tmp/apktool.jar d -f -o /tmp/mepb10_verify /Users/manjiang/Downloads/casio/mepb10-patched-v28.apk
sed -n '1,20p' /tmp/mepb10_verify/apktool.yml
sed -n '1,10p' /tmp/mepb10_verify/AndroidManifest.xml
```

## Actual Changes in This Patch

Final patch contents:

### `AndroidManifest.xml`

- add or update:
  - `<uses-sdk android:minSdkVersion="10" android:targetSdkVersion="28"/>`
- remove:
  - `android.permission.WRITE_EXTERNAL_STORAGE`

### `apktool.yml`

- `targetSdkVersion: 28`
- `versionCode: 3`
- `versionName: 1.1.1-p28`

### `res/xml/setting_pref.xml`

- replace the hardcoded Bluetooth settings class with the standard system action

### `smali/co/jp/casio/vp/mepb10/a.smali`

- change `b(Context)` to return `getFilesDir().getPath()`
- change `b()` to return `true`

## Minimal End-to-End Command Flow

```bash
curl -L -o /tmp/apktool.jar https://github.com/iBotPeaches/Apktool/releases/download/v2.11.1/apktool_2.11.1.jar

java -jar /tmp/apktool.jar d -f -o /tmp/mepb10_decoded mepb10.apk

# Manually patch:
# - /tmp/mepb10_decoded/AndroidManifest.xml
# - /tmp/mepb10_decoded/apktool.yml
# - /tmp/mepb10_decoded/res/xml/setting_pref.xml
# - /tmp/mepb10_decoded/smali/co/jp/casio/vp/mepb10/a.smali

java -jar /tmp/apktool.jar b /tmp/mepb10_decoded -o /Users/manjiang/Downloads/casio/mepb10-patched-v28.apk

jarsigner \
  -keystore ~/.android/debug.keystore \
  -storepass android \
  -keypass android \
  /Users/manjiang/Downloads/casio/mepb10-patched-v28.apk \
  androiddebugkey
```

## Result

The `mepb10-patched-v28.apk` produced with the process above was verified to:

- install successfully
- open normally
- stop showing the "built for an older Android version" warning

If further work is needed, the next layer is no longer packaging compatibility. The next layer is:

- Bluetooth connection stability
- actual print flow
- device or ROM-specific compatibility
