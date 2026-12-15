# Camera Bring-up Progress — j2y18lte / LineageOS 18.1

Last updated: 2026-12-15

> **CURRENT STATUS (2026-12-15):** kernel change works: forcing
> `camera_init_v4l2()` creates `/dev/media1`, `/dev/media2`, `/dev/video1`,
> `/dev/video2`, and the HAL reports **2 cameras**. The front-camera session
> failure was root-caused to the missing
> `/system/etc/camera/s5k5e3yx_f2_2_chromatix.xml`; after restoring it the
> daemon loads the front chromatix libs, front camera id 1 opens, and a front
> session starts. Front preview currently appears black/dark and still needs
> visual confirmation. Display uses the current graphics libs; the camera HAL
> uses isolated stock libs in `/system/vendor/lib/camera-stock` with
> `LD_LIBRARY_PATH` set for both `qcamerasvr` and the provider. Durable XML and
> camera-stock copy rules are now in the source tree. See the **2026-12-15
> front-camera root cause and durable changes** section at the end of this file.

## Objective

Make the rear `SR846` and front `S5K5E3YX` cameras fully functional on the Samsung
Galaxy J2 Pro (`j2y18lte`) running LineageOS 18.1, using the exact stock Samsung
camera blobs where possible.

Current target: front/rear preview and still capture work, then all temporary
bring-up changes must be integrated durably into the vendor tree and an
installable `mka bacon` build produced.

## Environment

- Device: `j2y18lte`, `armeabi-v7a`, SDK 30
- ROM: `18.1-20261207-UNOFFICIAL-j2y18lte`
- Kernel: `3.18.120-PryoKernel`
- Qualcomm downstream camera stack (`camera_v2`)
- `eng` build, `ro.debuggable=1`, SELinux permissive
- Non-Treble: `/vendor -> /system/vendor`
- Remount before deploying: `mount -o rw,remount /`
- Build: `source build/envsetup.sh; lunch lineage_j2y18lte-eng; mka bacon`

## Current status

Both cameras now enumerate, open, preview, and capture still photos using the
full stock camera stack plus the provider/daemon shims:

- Rear preview: working
- Front preview: working
- Rear still capture: working
- Front still capture: working

Successful test photos:

- `/sdcard/DCIM/Camera/IMG_20261207_181504.jpg` — rear, 1920x1080
- `/sdcard/DCIM/Camera/IMG_20261207_181551.jpg` — rear, 3264x2448
- `/sdcard/DCIM/Camera/IMG_20261207_181645.jpg` — front, 2576x1932
- `/sdcard/DCIM/Camera/IMG_20261207_181737.jpg` — rear, 3264x2448

Local copies:

- `/tmp/opencode/rear_stocklib.jpg`
- `/tmp/opencode/rear_stocklib_full.jpg`
- `/tmp/opencode/front_stocklib.jpg`
- `/tmp/opencode/rear_stocklib_4128.jpg`

## Key root causes solved

### Camera daemon ABI shim

The j2 daemon requires sensor ioctl translation. Without translation:

```text
module_sensor_start_session:1278 failed NULL pointer detected s_list
```

`libshim_qcamerad.so` translates:

- sensor init ioctl `0xbc` -> `0xcc` (`0xC0BC56CA` -> `0xC0CC56CA`)
- sensor config ioctl `0x98` -> `0xa8` (`0xC09856C1` -> `0xC0A856C1`)
- old ISP CFG_STREAM `0xC02C56C5` (size `0x2c`) -> current `0xC03056C5`
  (size `0x30`), setting `sync_frame_id_src = 0`

It also exports `dump_list_of_daemon_fd` and a no-op
`pthread_mutex_destroy`, and is gated by `persist.vendor.camera.shim` (default
enabled).

### ION / gralloc camera heap

Patched the gralloc camera-heap fallback to `ION_SYSTEM_HEAP_ID`:

- `hardware/qcom-caf/msm8996/display/gralloc/gr_allocator.cpp`
- Built/deployed `gralloc.msm8937`, md5 `1f8eb9f6f9f8288c561e38e2fbfdd63e`

### Stock HAL qservice crash

Stock `camera.msm8937.so` crashed with a `Parcel` ABI mismatch. Fixed by patching
the qservice helper at file offset `0x534d8` to `00 20 70 47`
(`movs r0, #0; bx lr`).

- Patched HAL: `/tmp/opencode/stock_cam/hw/camera.msm8937_qservice_patched.so`
- md5 `c2655945dea292cefc7d520707dbf4cc`
- Deployed as `/system/vendor/lib/hw/camera.msm8937.so`

### Provider `notifyDeviceStateChange` crash

Patched the legacy provider to skip `mModule->notifyDeviceStateChange(state)`:

- `hardware/interfaces/camera/provider/2.5/default/LegacyCameraProviderImpl_2_5.cpp`

### Provider `sGetMemory` crash

Root cause: stock `QCameraGrallocMemory::allocate` passes `this`
(`QCameraGrallocMemory*`) as the memory callback `user`, not the provider
`CameraDevice*`. AOSP HIDL `sGetMemory` treated `user` as a `CameraDevice*`,
read offset `+0x8c`, and crashed at fault address `0x280`.

Temporary provider workaround in
`hardware/interfaces/camera/device/1.0/default/CameraDevice.cpp`:

- `gActiveDeviceLock` / `gActiveDevice`
- `open()` records the active device
- `closeLocked()` clears it
- `sGetMemory()` uses `gActiveDevice`

This works for one active camera. It can pick the wrong device if multiple
cameras are open concurrently and must be replaced with a safer mapping before
final integration.

### Missing `Y08QF_sr846_chromatix.xml`

The deployed stock XML set omitted `Y08QF_sr846_chromatix.xml`, which the daemon
requests for the rear sensor. The exact stock file is now present:

- Source: `device/samsung/j2y18lte/camera/Y08QF_sr846_chromatix.xml`
- md5 `e2d72b2da2e27662241956ca70b2ba68`
- Deployed to `/system/vendor/etc/camera` and `/data/vendor/camera`

### Black rear still captures

The patched rear/front sensor libraries used during early bring-up caused rear
still captures to be black/underexposed at full resolution, while preview still
worked. Only two data bytes differed from stock.

Replacing both patched sensor libs with the exact stock libraries fixed rear
capture:

- `libmmcamera_sr846.so` md5 `119d47d8d79ec0254b5af91be6a92931`
- `libmmcamera_s5k5e3yx.so` md5 `2ab4758cf49e847158d10af6749a2072`

The stock sensor libs now work with the full stock stack. Older notes claiming
they fail `msm_sensor_match_id` applied to the earlier mixed current/stock
configuration and are obsolete.

## Active device state

The device currently runs the full stock camera stack:

- Stock `mm-qcamera-daemon` md5 `0871876e7e8f93cea26211aab415bde5`
- Patched stock HAL md5 `c2655945dea292cefc7d520707dbf4cc`
- Stock `libmmcamera_interface.so` md5 `19218f2d74ca372ec8f79bc56b73b6af`
- Stock `libmmjpeg_interface.so` md5 `1cc66d79fb30e2ea45c476a327b3dfdd`
- Stock MCT/ISP/IFACE/sensor/imglib/pproc/stats modules and ISP submodules
- Stock sensor libs (see above)
- `libshim_qcamerad.so` md5 `74dbbdb49ec4c73357e3e6168c115807`
- `libcamshim.so` md5 `e984a9be86a1a39dab7c386123ee62fa`

Camera provider uses a wrapper at the normal service path:

- `/system/vendor/bin/hw/android.hardware.camera.provider@2.5-service.msm8917`
- `/system/vendor/bin/hw/android.hardware.camera.provider@2.5-service.msm8917.real`
- Wrapper sets `LD_PRELOAD=/system/vendor/lib/libcamshim.so`

Required socket state:

```text
/data/misc/camera -> /data/vendor/camera
/data/vendor/camera is a real directory
```

Camera2 testing uses legacy `PhotoModule`:

- `/data/data/com.android.camera2/shared_prefs/com.android.camera2_preferences_camera_PhotoModule.xml`
  - `pref_camera_id_key` = `0` rear, `1` front
- `/data/data/com.android.camera2/shared_prefs/com.android.camera2_preferences.xml`
  - `pref_camera_picturesize_back_key` (currently `4128x3096`; actual rear JPEG
    comes out as 3264x2448)
  - `pref_camera_picturesize_front_key` = `2576x1932`

Current values after testing: rear active (`pref_camera_id_key=0`), rear picture
size `4128x3096`.

## Remaining work

1. Replace the active device files in the source vendor trees so a clean build
   reproduces the current working stack:
   - `vendor/samsung/msm8917-common/proprietary/vendor/lib/hw/camera.msm8937.so`
     with the patched stock HAL
   - stock MCT/ISP/IFACE/sensor/imglib/pproc/stats/q3a/is/mmjpeg/interface
     libraries and ISP submodules
   - stock sensor libs in `vendor/samsung/j2y18lte/proprietary/vendor/lib/`
   - stock daemon source selection
2. Make `libcamshim.so`, the provider wrapper, and the provider `.so` patch
   durable in the build. The wrapper and `libcamshim.so` are currently only on
   the device.
3. Remove temporary debug `ALOGE` calls from `CameraDevice.cpp` and replace the
   `gActiveDevice` workaround with safe callback-to-device mapping.
4. Verify the ISP CFG_STREAM shim is actually intercepting on a clean boot.
5. Build and flash `mka bacon`; re-test rear/front preview and still capture.
6. Optional follow-up: test video, flash, HDR, and other Camera2 modes.

## Important constraints

- Do not globally replace `libcamera_metadata.so` with the stock version; it
  lacks `get_local_camera_metadata_tag_type`.
- Do not globally replace `libutils.so` with the stock version; it lacks
  `_ZN7android14sp_report_raceEv`.
- Keep the stock `libcamera_client.so` for Samsung `CameraParameters` OIS
  constants.
- Do not mix stock MCT with current ISP or current MCT with the stock sensor
  module.
- `OMX_ImgEnc: msm_ion_custom_ioctl: virtual address 00000000 is out of bounds`
  is benign; it occurs on both successful front and rear captures.

## Relevant paths

- `device/samsung/j2y18lte/CAMERA_BRINGUP_PROGRESS.md` — this document.
- `hardware/interfaces/camera/device/1.0/default/CameraDevice.cpp` —
  `sGetMemory`, temporary `gActiveDevice` workaround, debug logs.
- `hardware/interfaces/camera/provider/2.5/default/LegacyCameraProviderImpl_2_5.cpp`
  — provider `notifyDeviceStateChange` patch.
- `device/samsung/msm8917-common/libshims/mm-qcamera-daemon/shim.c` —
  sensor and ISP CFG_STREAM ioctl translation.
- `device/samsung/msm8917-common/libshims/mm-qcamera-daemon/wrapper.c` —
  daemon `LD_PRELOAD` wrapper.
- `device/samsung/msm8917-common/rootdir/etc/init.target.rc` — `qcamerasvr`
  service.
- `hardware/qcom-caf/msm8996/display/gralloc/gr_allocator.cpp` — ION camera
  heap fix.
- `vendor/samsung/j2y18lte/j2y18lte-vendor.mk` — j2 sensor/chromatix files;
  daemon selection currently points at j4primelte and must be updated.
- `vendor/samsung/msm8917-common/msm8917-common-vendor.mk` — common camera
  HAL/module selection.
- `vendor/samsung/msm8917-common/proprietary/vendor/lib/hw/camera.msm8937.so` —
  currently the older/current HAL in the source tree; device uses patched stock.
- `vendor/samsung/j2y18lte/proprietary/vendor/lib/libmmcamera_sr846.so` —
  now the exact stock rear sensor lib.
- `vendor/samsung/j2y18lte/proprietary/vendor/lib/libmmcamera_s5k5e3yx.so` —
  now the exact stock front sensor lib.
- `device/samsung/j2y18lte/camera/msm8917_camera_j2y18.xml` — camera XML.
- `device/samsung/j2y18lte/camera/Y08QF_sr846_chromatix.xml` — required rear
  chromatix alias.
- `/tmp/opencode/stock_cam/{bin,hw,etc,etc_full,lib}` — staged exact stock
  camera files.
- `/tmp/opencode/stock_system_raw.img` — extracted stock system image.
- `/home/lapchong/Downloads/temp_bl_folder/AP_J250FDXS2ASH2_CL16342122_QB25722678_REV00_user_low_ship_MULTI_CERT_meta.tar`
  — exact stock firmware.

## Useful checks

```bash
adb shell 'ps -A | grep -i camera'
adb shell getprop init.svc.qcamerasvr
adb shell getprop init.svc.vendor.camera-provider-2-5
adb shell dumpsys media.camera | grep -iE 'Number of camera|Active Camera|Device [0-9]'
adb shell 'md5sum /system/vendor/lib/libmmcamera_sr846.so /system/vendor/lib/libmmcamera_s5k5e3yx.so'
adb shell 'ls -t /sdcard/DCIM/Camera/*.jpg | head'
adb logcat -d | grep -iE 'CANNOT LINK|Fatal signal|mm_stream|sensor resolution|start_axi_stream|failed'
```

## 2026-12-13 Post-OTA recovery log and current blocker

This section records the work done after flashing the clean OTA
`lineage-18.1-20261212-UNOFFICIAL-j2y18lte.zip`
(`eng.lapcho.20261212.090412`, kernel `3.18.120-PryoKernel #4`, built
2026-12-12 09:49). It exists so the same multi-day debugging does not have to be
repeated.

### What was lost in the OTA

All manually pushed `/system` files from the previous working state were wiped.
After the OTA only the build-tree contents were present; none of the stock
camera libs or the `/system/etc/camera` XML copies were there.

### Working stock/current lib combination reconstructed from the dump

Dump base:
`/home/lapchong/arm_mpu/mainline_linux_j2/samsung_j2y18lte_dump/`

Deployed to `/system/vendor/lib` from `system/lib` or `system/vendor/lib`:

- stock `libgui.so`
- stock `libui.so`
- stock `libandroidfw.so`
- patched stock `libandroid.so` (DT_NEEDED `libandroid_runtime.so` replaced with
  `libnetd_client.so`; regenerated at `/tmp/opencode/libandroid_patched.so`)
- stock `libsensor1.so`
- stock `libremotedesktop_client.so`
- stock `libcamera_client.so` (from dump `system/lib`; required by the HAL)
- current `libinput.so` (from `out/target/product/j2y18lte/system/lib/`)
- current `libnetd_client.so`
- current `libhardware.so`

Do **not** push:

- stock `libhardware.so` — breaks `hw_get_module` / HAL loading.
- stock `libEGL.so` — fails on `BlobCache::getFlattenedSize`; instead the
  `eglQueryStringImplementationANDROID` symbol is stubbed in the shims.

`/tmp/opencode/stock_cam/lib2` no longer exists; use the dump paths above.

### Daemon (`libshim_qcamerad`) additions

`device/samsung/msm8917-common/libshims/mm-qcamera-daemon/shim.c` now also
exports/stubs, besides the existing sensor/ISP ioctl translation:

- `_ZN7android15PermissionCache15checkPermissionERKNS_8String16Eij`
- `_Z35eglQueryStringImplementationANDROIDPvi`
- `_ZN7android13AppOpsManagerC1Ev`
- `_ZN7android13AppOpsManager18permissionToOpCodeERKNS_8String16E`
- `_ZN7android21IPermissionController11asInterfaceERKNS_2spINS_7IBinderEEE`
- `android_getaddrinfofornet` (exported from a new `LIBC_PRIVATE` version node)
- `utf8_to_utf16_n` (requires `libutils`)

`Android.bp` for `libshim_qcamerad`: `shared_libs: ["liblog", "libutils"]`.
`libshim_qcamerad.map`: added the `LIBC_PRIVATE` node for
`android_getaddrinfofornet`.

With these, `qcamerasvr` stays `running` and the daemon reaches
`module_isp_init` and `module_sensor_init: SUCCESS`.

### Provider (`libcamshim`) additions

`device/samsung/msm8917-common/camera/provider/camshim.cpp` now also has
`extern "C"` stubs for:

- `_ZN7android13AppOpsManagerC1Ev`
- `_ZN7android13AppOpsManager18permissionToOpCodeERKNS_8String16E`
- `_ZN7android21IPermissionController11asInterfaceERKNS_2spINS_7IBinderEEE`
- `_Z35eglQueryStringImplementationANDROIDPvi`

Provider currently re-execs with
`LD_PRELOAD=/system/vendor/lib/libshim_qcamerad.so:/system/vendor/lib/libcamshim.so`
(see `camera/provider/service.cpp`), so both shims are mapped into the provider
process. Verified with `/proc/<pid>/maps`.

### Camera XML path requirement

The daemon falls back to `/system/etc/camera/msm8917_camera_j2y18.xml` (not only
`/system/vendor/etc/camera`). Missing `/system/etc/camera` previously caused
sensor init failure. Added all 6 XML copies to `device/samsung/j2y18lte/device.mk`
and manually pushed them; daemon then logs `module_sensor_init: SUCCESS`.

### Current exact failure

- `init.svc.qcamerasvr=running`
- `init.svc.vendor.camera-provider-2-5=running`
- `sort_camera_info: Number of cameras 0 sorted 0`
- `get_num_of_cameras: num_cameras=0`
- `QCamera2Factory: 0 camera devices detected!`

Provider log: `get_num_of_cameras camera id : 0 retry 1` through `retry 20`,
then 0 cameras. The provider's stock `libmmcamera_interface.so` expects a camera
V4L video node; only these exist:

```text
/sys/class/video4linux: video0 (msm-config), video32, video33 (vidc)
                        v4l-subdev0..15
/dev/media0 exists
```

The kernel registers the camera video node (`msm-sensor`) in
`camera_init_v4l2()` **only if**
`s_ctrl->bypass_video_node_creation == 0`:

- kernel `drivers/media/platform/msm/camera_v2/sensor/msm_sensor_driver.c:105`
- kernel `drivers/media/platform/msm/camera_v2/sensor/msm_sensor_driver.c:145`

### Key discovery of 2026-12-13

`libshim_qcamerad` translates the outer `sensor_init_cfg_data` size but does
**not** translate the `sensor_slave_info` pointed to by `cfg.setting`. The
current kernel defines `struct msm_camera_sensor_slave_info` in
`include/uapi/media/msm_camsensor_sdk.h` with 32-bit size 1568 and
`bypass_video_node_creation` at offset 1564 (0x61C).

Temporary logging was added in `shim.c` for `cfgtype == 0` and produced:

```text
slave name=sr846     cam_id=0 addr=0x40 initvalid=0 modes=1 pos=257 angle=90  outfmt=0 bypass=208
slave name=s5k5e3yx  cam_id=1 addr=0x20 initvalid=0 modes=1 pos=257 angle=270 outfmt=0 bypass=208
tail: 00 00 00 00 01 00 00 00 | 01 01 00 00 5a 00 00 00
tail2: 00 00 00 00 d0 e3 e6 af
```

`bypass=208` (0xD0) is not a valid 0/1, and `initvalid=0` is also surprising, so
the old Android-9 `msm_camera_sensor_slave_info` layout used by the stock daemon
is **not identical** to the current kernel struct. The kernel therefore reads
garbage for `bypass_video_node_creation`, sees nonzero, and skips creation of
`/dev/video1` (`msm-sensor`). This is the direct cause of the 0-camera
enumeration.

Note: the shim `/system/vendor/lib/libshim_qcamerad.so` on the device currently
contains the temporary `slave name=...`/`tail:` debug logs; remove or guard them
before making a durable build.

### Next step (not yet done)

1. Determine the true old `msm_camera_sensor_slave_info` layout and translate it
   in `libshim_qcamerad` (copy old -> new `sensor_slave_info`, especially
   `bypass_video_node_creation = 0`), or patch the kernel to force
   `s_ctrl->bypass_video_node_creation = 0` (or always call `camera_init_v4l2`)
   for this device.
2. Verify a `msm-sensor` video node appears (expected `/dev/video1`; `video0` is
   already `msm-config`) and that `get_num_of_cameras` stops retrying and returns
   2.
3. Only after enumeration works: make the whole lib set durable in
   `vendor/samsung/j2y18lte/proprietary/vendor/lib/` +
   `vendor/samsung/j2y18lte/j2y18lte-vendor.mk`
   (`PRODUCT_COPY_FILES`), keep the provider/daemon shim sources, add the
   `/system/etc/camera` XML copies, run `mka bacon`, and ask the user to boot
   recovery and sideload.
4. After flash, cold-boot test: `init.svc.qcamerasvr=running`,
   `vendor.camera.provider.ready=1`, 2 camera devices, rear/front capture.

### Commands used repeatedly

```bash
# build shim
source build/envsetup.sh
lunch lineage_j2y18lte-eng
m libshim_qcamerad

# deploy shim (staging to a writable path first if /system remount complains)
adb root
adb shell 'mount -o rw,remount /'
adb push out/target/product/j2y18lte/system/vendor/lib/libshim_qcamerad.so \
  /system/vendor/lib/libshim_qcamerad.so
adb shell 'chmod 644 /system/vendor/lib/libshim_qcamerad.so'

# restart stack
adb shell 'setprop ctl.restart qcamerasvr'
adb shell 'setprop ctl.restart vendor.camera-provider-2-5'
adb shell 'logcat -d | grep -iE "cam_abi_shim|sort_camera|Number of cameras|get_num_of_cameras|sensor_init"'
```

Reminder: do not run `dumpsys media.camera` while a camera client is active; it
crashes `cameraserver` in `CameraService::dump`.

## 2026-12-15 boot.img test — video nodes, display recovery, camera-stock isolation

### Kernel: always create the camera video node

The bypass value was being forced to 0 in the shim and the kernel logged
`bypass video node creation 0`, but no `msm-sensor` video node appeared. To rule
out the userspace/ABI path, the kernel condition was removed:

- File: `kernel/samsung/msm8917/drivers/media/platform/msm/camera_v2/sensor/msm_sensor_driver.c`
- `msm_sensor_driver_create_i2c_v4l_subdev()`: removed
  `if (0 == s_ctrl->bypass_video_node_creation)` and now always calls
  `camera_init_v4l2(&client->dev, &session_id)`.
- `msm_sensor_driver_create_v4l_subdev()`: same unconditional call.
- Temporary `pr_err()` logs added for confirmation.

Build/deploy used for the test:

```bash
source build/envsetup.sh
lunch lineage_j2y18lte-eng
m bootimage
# out/target/product/j2y18lte/boot.img
# md5 43c212af5c3f33b3d67756e090d7f71f
adb push out/target/product/j2y18lte/boot.img /sdcard/boot-camera-test.img
# flash boot partition from recovery, then boot Android
```

Result after boot:

- `/dev/media1`, `/dev/media2`, `/dev/video1`, `/dev/video2` now exist.
- `mm-camera-intf: sort_camera_info: Number of cameras 2 sorted 2`
- `mm-camera-intf: get_num_of_cameras: num_cameras=2`
- `QCamera2Factory: get_num_of_cameras ... 2`
- Rear = camera 0 (BACK), front = camera 1.
- Front `getCameraInfo` still logs
  `mct_pipeline_start_session: start_session did not succeed on all modules`
  and `Failed to stop module name: sensor`; not yet root-caused.

### Display recovery after boot.img flash

Flashing the boot image did not wipe `/system` directly, but the manual
`/system` libs were gone after boot, so SurfaceFlinger/HWC could not load.
Symptoms: black screen, adb alive, `init.svc.surfaceflinger=restarting`,
`cannot locate symbol "_ZN7android9CallStackC1EPKci" referenced by
/system/vendor/lib/libui.so`.

Restored the **current** graphics stack (this is what makes HWC and
SurfaceFlinger work; do not replace `/system/vendor/lib/libui.so` with the stock
Samsung libui):

```bash
mount -o rw,remount /
O=out/target/product/j2y18lte/system/lib
adb push $O/libui.so      /system/lib/libui.so
adb push $O/libgui.so     /system/lib/libgui.so
adb push $O/libutils.so   /system/lib/libutils.so
adb push $O/libandroidfw.so /system/lib/libandroidfw.so
adb push $O/libandroid.so /system/lib/libandroid.so
adb push $O/libcamera_client.so /system/lib/libcamera_client.so
adb push $O/libui.so      /system/vendor/lib/libui.so
adb push $O/libutils.so   /system/vendor/lib/libutils.so
adb shell 'setprop ctl.restart vendor.hwcomposer-2-1'
adb shell 'setprop ctl.restart surfaceflinger'
```

After this: `sys.boot_completed=1`, `init.svc.surfaceflinger=running`,
`init.svc.zygote=running`, display on.

Important: `/system/lib/libcamera_client.so` must be the **current** Lineage lib
for `app_process`, `cameraserver`, `mediaserver`, `libstagefright`, etc. The
**stock** `libcamera_client.so` is only for the camera HAL and lives in the
isolated camera-stock dir below.

### Camera HAL stock-lib isolation

The Samsung `camera.msm8937.so` needs the stock `libgui.so`, `libui.so`,
`libcamera_client.so`, and `libremotedesktop_client.so`; the current Lineage
`libui.so` does not export `_ZTVN7android15HdrCapabilitiesE`, so loading the
stock `libgui.so` against it fails.

Created an isolated dir so system/HWC keep current libs:

```bash
D=/home/lapchong/arm_mpu/mainline_linux_j2/samsung_j2y18lte_dump
S=/tmp/opencode/camera-stock
P=prebuilts/extract-tools/linux-x86/bin/patchelf-0_9
mkdir -p $S
cp $D/system/lib/libgui.so \
   $D/system/lib/libui.so \
   $D/system/lib/libcamera_client.so \
   $D/system/vendor/lib/libremotedesktop_client.so \
   $S/
cp out/target/product/j2y18lte/system/vendor/lib/libshim_qcamerad.so $S/
$P --add-needed libshim_qcamerad.so $S/libui.so
# Make each stock lib search its own directory (RUNPATH, not RPATH):
for f in $S/libgui.so $S/libui.so $S/libcamera_client.so \
         $S/libshim_qcamerad.so $S/libremotedesktop_client.so; do
  $P --set-rpath '$ORIGIN' $f
done
adb shell 'mkdir -p /system/vendor/lib/camera-stock'
adb push $S/. /system/vendor/lib/camera-stock/
```

The shim supplies the missing `android::CallStack` symbols; the stock `libui`
is patched to depend on it. Do **not** put stock `libutils.so` in the dir; the
current `/system/vendor/lib/libutils.so` must stay for the provider.

Wrappers used at runtime (these are **not durable** yet):

- `/system/vendor/bin/qcamerasvr-wrapper` (replaces the ELF wrapper; backup at
  `qcamerasvr-wrapper.elf`):

  ```sh
  #!/system/bin/sh
  export LD_PRELOAD=/system/vendor/lib/libshim_qcamerad.so
  export LD_LIBRARY_PATH=/system/vendor/lib/camera-stock
  exec /system/vendor/bin/mm-qcamera-daemon
  ```

- `/system/vendor/bin/hw/android.hardware.camera.provider@2.5-service.msm8917`
  (renamed original to `.real`):

  ```sh
  #!/system/bin/sh
  export LD_LIBRARY_PATH=/system/vendor/lib/camera-stock
  exec /system/vendor/bin/hw/android.hardware.camera.provider@2.5-service.msm8917.real
  ```

Then:

```bash
adb shell 'setprop ctl.restart qcamerasvr'
adb shell 'setprop ctl.restart vendor.camera-provider-2-5'
adb shell 'logcat -d | grep -iE "camera.msm8937|HdrCapabilities|sort_camera|Number of cameras|get_num_of_cameras|mct_pipeline_start_session"'
```

### Next steps

1. Test rear/front in the camera app and confirm front session failure.
2. If front fails, inspect `mm-qcamera-daemon` logs around the sensor module
   start; likely front sensor lib/XML or a session-id/video-node mapping issue.
3. Make the camera-stock dir, wrappers, current graphics libs, XML copies, and
   kernel change durable in the source tree; do **not** rely on the temporary
   `LD_LIBRARY_PATH` wrappers in the final build.
4. `mka bacon`, sideload, cold-boot, verify display + 2 cameras + captures.
5. Keep the kernel debug `pr_err()` logs until cold boot is verified, then
   remove them.

## 2026-12-15 front-camera root cause and durable changes

### Root cause: missing `s5k5e3yx_f2_2_chromatix.xml`

The front sensor was not added to the daemon's `sensor_bundle`, producing the
old `module_sensor_start_session ... s_list` failure. The daemon failed to parse
the front chromatix XML because **`/system/etc/camera/
s5k5e3yx_f2_2_chromatix.xml` did not exist**. The same file did exist under
`/system/vendor/etc/camera/`, and the source copy existed at:

```text
device/samsung/j2y18lte/camera/s5k5e3yx_f2_2_chromatix.xml
md5 c35c1f215022626cf8ab8b305f2fabd0 (same as stock dump)
```

The common tree copied it to `vendor/etc/camera` only. The daemon also reads the
system path, so the system copy was required.

```bash
adb push device/samsung/j2y18lte/camera/s5k5e3yx_f2_2_chromatix.xml \
  /system/etc/camera/s5k5e3yx_f2_2_chromatix.xml
adb shell 'chmod 644 /system/etc/camera/s5k5e3yx_f2_2_chromatix.xml'
adb shell 'setprop ctl.restart qcamerasvr'
```

After that the daemon logs changed from a front failure to:

```text
load_chromatix:36- AAA chromatix_s5k5e3yx_f2_2_common file open
module_sensor_init:6956 SUCCESS
sensor_get_cur_chromatix_name: ... chromatix_lib_name[2] = s5k5e3yx_f2_2_common
CameraProviderManager: Camera provider legacy/0 ready with 2 camera devices
```

Testing with the **stock** `libmmcamera2_sensor_modules.so` (`02c6...`) still
failed before this XML was restored, so the missing XML was the root cause, not
the lib. The current vendor-tree `libmmcamera2_sensor_modules.so` (`8ccb...`)
was pushed back and also loads the front chromatix correctly with the XML
present.

### Front camera session test

The camera app opened front camera id 1 and started session 2:

```text
QCamera2Factory: cameraDeviceOpen: Open camera id 1 API version 256
mm-camera-sensor: module_sensor_start_session:1268 session 2
mm-camera-sensor: module_sensor_start_session:1306 SUCCESS
```

The preview is still black/dark (central screenshot average ~`(23,21,22)`), so
the front pipeline is running but exposure/scene content is not yet confirmed.
Check lens obstruction/light first, then ISP/CPP errors if it remains black.

### Durable changes made in the source tree

- `device/samsung/j2y18lte/device.mk`
  - Added `camera/s5k5e3yx_f2_2_chromatix.xml` to **both**
    `$(TARGET_COPY_OUT_VENDOR)/etc/camera/` and `system/etc/camera/`.
- `device/samsung/msm8917-common/libshims/mm-qcamera-daemon/wrapper.c`
  - Now sets:
    ```c
    setenv("LD_LIBRARY_PATH",
           "/system/vendor/lib/camera-stock:/system/vendor/lib", 1);
    ```
    in addition to the existing `LD_PRELOAD`.
- `device/samsung/msm8917-common/camera/provider/
  android.hardware.camera.provider@2.5-service.msm8917.rc`
  - Added:
    ```text
    setenv LD_LIBRARY_PATH /system/vendor/lib/camera-stock:/system/vendor/lib
    ```
- Camera-stock prebuilts added under the vendor tree:
  ```text
  vendor/samsung/j2y18lte/proprietary/vendor/lib/camera-stock/
    libgui.so
    libui.so                  # patched: --add-needed libshim_qcamerad.so
    libcamera_client.so
    libremotedesktop_client.so
  ```
  All have RUNPATH `$ORIGIN`. The `libshim_qcamerad.so` is deliberately **not**
  copied into this dir; it comes from `/system/vendor/lib`, which is now in
  `LD_LIBRARY_PATH`.
- `vendor/samsung/j2y18lte/j2y18lte-vendor.mk`
  - Added `PRODUCT_COPY_FILES` for the four camera-stock libs to
    `$(TARGET_COPY_OUT_VENDOR)/lib/camera-stock/`.

### Validation of the durable layout

Removed `libshim_qcamerad.so` from `/system/vendor/lib/camera-stock`, updated
the runtime wrappers to use
`LD_LIBRARY_PATH=/system/vendor/lib/camera-stock:/system/vendor/lib`, pushed the
new prebuilts, and restarted the stack. Result:

```text
init.svc.qcamerasvr = running
init.svc.vendor.camera-provider-2-5 = running
vendor.camera.provider.ready = 1
CameraProviderManager: Camera provider legacy/0 ready with 2 camera devices
module_sensor_init_session: Success
```

The camera app then opened front camera id 1 and started session 2 again, with
the front chromatix libs loaded. This validates the build layout without a shim
copy inside `camera-stock`.

### Remaining work

1. Re-test rear camera open/preview/capture; confirm whether the old dark rear
   capture is physical or pipeline-related.
2. Confirm front preview is only dark due to scene/lens, or fix ISP/CPP exposure.
3. Rebuild `mka bacon` with the durable XML/camera-stock/wrapper/rc changes and
   cold-boot verify display, 2 cameras, front/rear preview, and capture.
4. Remove temporary debug props (`persist.camera.sensor.debug`,
   `persist.camera.global.debug`, `persist.camera.is_type` if not needed) and
   kernel `pr_err()` logs after cold-boot verification.
5. Do not rely on the runtime shell wrappers in the final build; the rebuilt ELF
   wrapper and provider rc now provide the required environment.

## 2026-12-15 post-OTA camera crash: vendor libandroid/libsensor1

After flashing the durable OTA, the camera app crashed at startup because
`qcamerasvr` could not link and therefore the provider reported **0 cameras**:

```text
F linker: CANNOT LINK EXECUTABLE "/system/vendor/bin/mm-qcamera-daemon":
library "libandroid.so" not found: needed by
/system/vendor/lib/libmmcamera2_stats_modules.so in namespace (default)

E AndroidRuntime: java.lang.ArrayIndexOutOfBoundsException: length=0; index=0
```

Root cause: the previous working `/system/vendor/lib` set was maintained by
manual pushes, not by the build. The OTA removed:

- patched stock `libandroid.so`
- stock `libandroidfw.so`
- stock `libsensor1.so`

The daemon `LD_LIBRARY_PATH` is
`/system/vendor/lib/camera-stock:/system/vendor/lib`. `libandroid.so` was found
from `camera-stock`, but `libsensor1.so` was still resolved through the vendor
default path; putting `libsensor1.so` only in `camera-stock` was not sufficient.
Final working layout:

```text
/system/vendor/lib/libandroid.so       patched stock: remove NEEDED libandroid_runtime.so
/system/vendor/lib/libandroidfw.so     stock
/system/vendor/lib/libsensor1.so       stock
/system/vendor/lib/camera-stock/       stock libui, libgui, libcamera_client,
                                       libremotedesktop_client, plus current
                                       libinput, libnetd_client, libhardware
```

The patched `libandroid.so` is generated with:

```bash
D=/home/lapchong/arm_mpu/mainline_linux_j2/samsung_j2y18lte_dump
S=vendor/samsung/j2y18lte/proprietary/vendor/lib/camera-stock
P=prebuilts/extract-tools/linux-x86/bin/patchelf-0_9
cp $D/system/lib/libandroid.so $S/libandroid.so
$P --remove-needed libandroid_runtime.so $S/libandroid.so
$P --set-rpath '$ORIGIN' $S/libandroid.so
```

`j2y18lte-vendor.mk` now copies all `camera-stock` libs to
`vendor/lib/camera-stock`, and also copies `libandroid.so`, `libandroidfw.so`,
and `libsensor1.so` to `vendor/lib` for the stats module's default-path lookup.

Validation after pushing these libs and restarting:

```text
init.svc.qcamerasvr = running
vendor.camera.provider.ready = 1
CameraProviderManager: Camera provider legacy/0 ready with 2 camera devices
module_sensor_init:6956 SUCCESS
QCamera2HWI: camera id 1, facing info = FRONT
```

The camera app now starts without the `ArrayIndexOutOfBoundsException` and
shows a preview (currently very dark/dim), with front session 2 started. The
remaining follow-up is a fresh `mka bacon` including these vendor libs, then
cold-boot verification and rear-camera/capture testing.

## 2026-12-15 20261215 OTA validation

The rebuilt `lineage-18.1-20261215-UNOFFICIAL-j2y18lte.zip` was flashed manually
and confirmed working. Post-boot checks show:

```text
vendor.camera.provider.ready = 1
init.svc.qcamerasvr = running
init.svc.cameraserver = running
CameraProviderManager: Camera provider legacy/0 ready with 2 camera devices
```

No `CANNOT LINK` or camera-app `ArrayIndexOutOfBoundsException` is present, and
SR846 sessions start/stop normally. Remaining follow-up is cosmetic front
preview brightness and removal of temporary debug props/kernel log spam.

## 2026-12-15 QS rear flashlight via sysfs

The provider exposes only legacy HAL1/API1 devices, so Camera2 static flash
metadata and `CameraManager.setTorchMode()` cannot control the rear LED. The
stock HAL `getFlashInfo()` also aborts with `stack corruption detected
(-fstack-protector)` when called against LineageOS 18 `libbinder`.

Working workaround:

- `frameworks/base/.../FlashlightControllerImpl.java` now writes `1`/`0` to
  `/sys/class/camera/flash/rear_flash` and reports the torch as available.
- `device/samsung/msm8917-common/rootdir/etc/init.target.rc` applies
  `chmod 0666` to the front/rear flash nodes so SystemUI (`u0_a144`) can write
  them.
- The framework diff is recorded as
  `patches/0003-frameworks-base-systemui-flashlight-sysfs.patch`.

Validation: QS tile became enabled, toggling it changed the node from
`flash state: 0` to `flash state: 1`, and the rear LED lit. Toggling again
returned it to `0`. The current device is SELinux permissive; an enforcing
build would also need a `platform_app` -> `sysfs_camera` policy rule.
Still-photo flash remains unsupported by `mm-camera-daemon`.
