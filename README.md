CyanogenMod 11.0
================

开始构建
--------

1. 创建工作目录：

   ```bash
   mkdir -p CM11 && cd CM11
   ```

2. 初始化 CyanogenMod 11.0 源码树：

   ```bash
   repo init -u https://github.com/CyanogenMod/android.git -b cm-11.0
   ```

3. 克隆本仓库作为 local manifest：

   ```bash
   git clone https://github.com/suisui20100416/android_local_manifests_lte26007 .repo/local_manifests -b cm-11.0
   ```

4. 同步源码：

   ```bash
   repo sync --no-tags --no-clone-bundle --force-sync -c -j8
   ```

5. 编译：

   ```bash
   . build/envsetup.sh
   lunch cm_lte26007-userdebug
   make -j8 bacon
   ```

   标准 CyanogenMod 刷机包输出到
   `out/target/product/lte26007/cm-11-YYYYMMDD-UNOFFICIAL-lte26007.zip`。

生成可刷入的 OTA 包
------------------

编译生成的包**不能直接刷入**。
红米2A（lte26007）使用联芯的 kernel/ramdisk分离分区（`kernel`、`ramdisk_amt1`、`ramdisk_recovery`）
没有统一的 boot/recovery 分区。

用设备树中提供的工具转换：

```bash
python3 device/xiaomi/lte26007/tools/patch-ota-for-lc.py out/target/product/lte26007/cm-11-*-UNOFFICIAL-lte26007.zip
```

工具会：

- 把 `boot.img` 拆成内核（写入 `kernel`/p10）和 ramdisk（写入 `ramdisk_amt1`/p12，并额外写入 `ramdisk`/p11 作为兜底）；
- 把 recovery ramdisk（`ramdisk-recovery.img`）写入`ramdisk_recovery`/p14；
- 添加 Mali/OMX 库所需的 EGL/OMX symlink；
- 用 CyanogenMod 的 testkey 重新签名。

原包会被重命名为 `<原文件名>.bak`。

编译环境要求
------------

- `repo`、`git`、`curl`
- JDK 7
- Python 2
- Python 3
- bison 2.7
- gcc-11
- 常规的 Android 编译依赖（参见 CyanogenMod wiki）
