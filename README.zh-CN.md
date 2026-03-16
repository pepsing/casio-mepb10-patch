# 如何从 `mepb10.apk` 得到 `mepb10-patched-v28.apk`

本文档记录的是修补过程，不是安装说明。

目标是把 CASIO 的老版 `mepb10.apk` 做成一个在新 Android 上更容易运行的补丁包：

- 输出文件：`mepb10-patched-v28.apk`
- 主要目的：
  - 去掉“此应用专为旧版 Android 打造”的系统提示
  - 修复旧存储路径带来的兼容问题
  - 修复应用里写死的旧蓝牙设置页入口

## 目录中的文件

- `mepb10.apk`
  - 原始 APK
- `mepb10-patched.apk`
  - 早期测试包
- `mepb10-patched-v28.apk`
  - 最终补丁包

## 原始问题

对 `mepb10.apk` 解包分析后，可以得到几个关键结论：

1. 这是一个纯 Java 老 APK，没有 `lib/*.so` 原生库，适合做最小兼容修补。
2. 原包没有合理的现代 `targetSdkVersion`，会被新 Android 当成面向过旧版本开发。
3. 原包依赖旧式外部存储路径。
4. 原包在设置页里写死了旧系统的蓝牙设置类名。

所以修补策略不是“重写整个 App”，而是：

1. 解包
2. 改 Manifest / 资源 / smali
3. 重打包
4. 重新签名

## 需要的工具

最少需要这些：

- Java
- `apktool`
- `jarsigner`
- `keytool`

在 macOS 上可以先确认：

```bash
java -version
which jarsigner
which keytool
```

下载 `apktool`：

```bash
curl -L -o /tmp/apktool.jar https://github.com/iBotPeaches/Apktool/releases/download/v2.11.1/apktool_2.11.1.jar
```

## 第一步：解包 APK

在当前目录执行：

```bash
java -jar /tmp/apktool.jar d -f -o /tmp/mepb10_decoded mepb10.apk
```

解包后主要会修改这些文件：

- `/tmp/mepb10_decoded/AndroidManifest.xml`
- `/tmp/mepb10_decoded/apktool.yml`
- `/tmp/mepb10_decoded/res/xml/setting_pref.xml`
- `/tmp/mepb10_decoded/smali/co/jp/casio/vp/mepb10/a.smali`

## 第二步：修改 `targetSdkVersion`

### 要改哪里

同时改两处：

1. `AndroidManifest.xml`
2. `apktool.yml`

### 修改目标

把 `targetSdkVersion` 统一改成 `28`。

原因：

- 之前测试过 `24`，应用能装能开，但系统仍然会提示“此应用专为旧版 Android 打造”
- 提升到 `28` 后，该提示消失
- 不继续升到 `31+`，是为了避免 Android 12+ 新蓝牙权限模型带来额外兼容成本

### 示例修改

`AndroidManifest.xml`：

```xml
<uses-sdk android:minSdkVersion="10" android:targetSdkVersion="28"/>
```

`apktool.yml`：

```yaml
sdkInfo:
  minSdkVersion: 10
  targetSdkVersion: 28
```

## 第三步：移除旧外部存储依赖

原包会把数据写到老式外部存储目录。新 Android 上这类路径容易带来兼容问题。

需要修改：

- `smali/co/jp/casio/vp/mepb10/a.smali`

### 需要改的逻辑

把这个方法：

```smali
.method public static b(Landroid/content/Context;)Ljava/lang/String;
```

从“拼接旧外部存储路径”改成：

- 直接返回 `Context.getFilesDir().getPath()`

也就是让历史记录、配对信息、崩溃日志等数据写入应用私有目录。

### 同时改这个方法

```smali
.method public static b()Z
```

原始逻辑是检查外部存储是否 mounted。  
补丁版直接返回 `true`：

```smali
.method public static b()Z
    .locals 1

    const/4 v0, 0x1

    return v0
.end method
```

这样可以避免后续代码继续把“外部存储状态”当成前置条件。

## 第四步：修复蓝牙设置页入口

需要修改：

- `/tmp/mepb10_decoded/res/xml/setting_pref.xml`

原始写法会写死旧系统类名：

```xml
<intent android:targetPackage="com.android.settings"
        android:action="android.settings.BLUETOOTH_SETTINGS"
        android:targetClass="com.android.settings.bluetooth.BluetoothSettings" />
```

补丁版改成只保留标准系统 Action：

```xml
<intent android:action="android.settings.BLUETOOTH_SETTINGS" />
```

这样由系统自己决定跳到哪个蓝牙设置页。

## 第五步：移除不再需要的旧权限

在 `AndroidManifest.xml` 中，原包有：

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
```

因为数据已经改写到应用私有目录，这个权限可以去掉。

保留的权限是：

- `android.permission.INTERNET`
- `android.permission.BLUETOOTH`
- `android.permission.BLUETOOTH_ADMIN`

## 第六步：提升版本号

为了避免和前一个补丁包冲突，建议在 `apktool.yml` 里顺手把版本号抬高：

```yaml
versionInfo:
  versionCode: 3
  versionName: 1.1.1-p28
```

这样更方便安装测试，不容易遇到“同版本无法覆盖”的情况。

## 第七步：重打包

执行：

```bash
java -jar /tmp/apktool.jar b /tmp/mepb10_decoded -o /Users/manjiang/Downloads/casio/mepb10-patched-v28.apk
```

如果成功，会得到：

- `mepb10-patched-v28.apk`

## 第八步：签名

Android APK 需要签名才能安装。

如果你已有调试签名：

```bash
jarsigner \
  -keystore ~/.android/debug.keystore \
  -storepass android \
  -keypass android \
  /Users/manjiang/Downloads/casio/mepb10-patched-v28.apk \
  androiddebugkey
```

如果你没有 `~/.android/debug.keystore`，可以自己生成：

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

## 第九步：验证结果

### 1. 验证签名

```bash
jarsigner -verify -certs /Users/manjiang/Downloads/casio/mepb10-patched-v28.apk
```

### 2. 验证关键配置

重点确认：

- 目标 SDK 是 `28`
- 版本号已经提高
- 不再包含 `WRITE_EXTERNAL_STORAGE`

最简单的做法是重新解包检查：

```bash
java -jar /tmp/apktool.jar d -f -o /tmp/mepb10_verify /Users/manjiang/Downloads/casio/mepb10-patched-v28.apk
sed -n '1,20p' /tmp/mepb10_verify/apktool.yml
sed -n '1,10p' /tmp/mepb10_verify/AndroidManifest.xml
```

## 本次实际使用的修改点

这次最终补丁实际包含以下变更：

### `AndroidManifest.xml`

- 增加或修改：
  - `<uses-sdk android:minSdkVersion="10" android:targetSdkVersion="28"/>`
- 删除：
  - `android.permission.WRITE_EXTERNAL_STORAGE`

### `apktool.yml`

- `targetSdkVersion: 28`
- `versionCode: 3`
- `versionName: 1.1.1-p28`

### `res/xml/setting_pref.xml`

- 蓝牙设置页从写死旧类名改为标准 Action

### `smali/co/jp/casio/vp/mepb10/a.smali`

- `b(Context)` 改为返回 `getFilesDir().getPath()`
- `b()` 改为直接返回 `true`

## 一套完整命令示例

下面是一套从原始 APK 到补丁 APK 的最小流程：

```bash
curl -L -o /tmp/apktool.jar https://github.com/iBotPeaches/Apktool/releases/download/v2.11.1/apktool_2.11.1.jar

java -jar /tmp/apktool.jar d -f -o /tmp/mepb10_decoded mepb10.apk

# 手动修改：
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

## 结果

按上面的过程生成的 `mepb10-patched-v28.apk`，已经验证过：

- 能成功安装
- 能正常打开
- 不再弹出“此应用专为旧版 Android 打造”的提示

后续如果还要继续优化，下一阶段就不是“打包兼容”问题了，而是：

- 蓝牙连接稳定性
- 实际打印流程
- 不同手机 ROM 的兼容性
