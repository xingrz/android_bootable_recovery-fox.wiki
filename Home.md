```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>

  <!-- Re-add removed Darwin toolchain -->
  <project path="system/libufdt" name="platform/system/libufdt" groups="pdk" />
  <project path="prebuilts/clang/host/darwin-x86" name="platform/prebuilts/clang/host/darwin-x86" groups="pdk,darwin" clone-depth="1" />
  <project path="prebuilts/gcc/darwin-x86/aarch64/aarch64-linux-android-4.9" name="platform/prebuilts/gcc/darwin-x86/aarch64/aarch64-linux-android-4.9" groups="pdk,darwin,arm" clone-depth="1" />
  <project path="prebuilts/gcc/darwin-x86/arm/arm-linux-androideabi-4.9" name="platform/prebuilts/gcc/darwin-x86/arm/arm-linux-androideabi-4.9" groups="pdk,darwin,arm" clone-depth="1" />
  <project path="prebuilts/gcc/darwin-x86/host/i686-apple-darwin-4.2.1" name="platform/prebuilts/gcc/darwin-x86/host/i686-apple-darwin-4.2.1" groups="pdk,darwin" clone-depth="1" />
  <project path="prebuilts/go/darwin-x86" name="platform/prebuilts/go/darwin-x86" groups="darwin,pdk,tradefed" clone-depth="1" />
  <project path="prebuilts/python/darwin-x86/2.7.5" name="platform/prebuilts/python/darwin-x86/2.7.5" groups="darwin,pdk,pdk-cw-fs,pdk-fs" clone-depth="1" />

  <!-- Remove unused Linux toolchain -->
  <remove-project name="platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9" />
  <remove-project name="platform/prebuilts/gcc/linux-x86/arm/arm-linux-androideabi-4.9" />
  <remove-project name="platform/prebuilts/gcc/linux-x86/host/x86_64-linux-glibc2.15-4.8" />
  <remove-project name="platform/prebuilts/gcc/linux-x86/x86/x86_64-linux-android-4.9" />
  <remove-project name="platform/prebuilts/go/linux-x86" />
  <remove-project name="platform/prebuilts/python/linux-x86/2.7.5" />

  <!-- Replace repos with macOS fix -->
  <remove-project name="Build" />
  <project path="build/make" name="xingrz/android_build" remote="github" revision="fox_9.0">
    <copyfile src="core/root.mk" dest="Makefile" />
    <linkfile src="CleanSpec.mk" dest="build/CleanSpec.mk" />
    <linkfile src="buildspec.mk.default" dest="build/buildspec.mk.default" />
    <linkfile src="core" dest="build/core" />
    <linkfile src="envsetup.sh" dest="build/envsetup.sh" />
    <linkfile src="target" dest="build/target" />
    <linkfile src="tools" dest="build/tools" />
  </project>

  <remove-project name="android_build_soong" />
  <project path="build/soong" name="xingrz/android_build_soong" remote="github" revision="android-9.0">
      <linkfile src="root.bp" dest="Android.bp" />
      <linkfile src="bootstrap.bash" dest="bootstrap.bash" />
  </project>

  <remove-project name="android_vendor_omni" />
  <project path="vendor/omni" name="xingrz/android_vendor_omni" remote="github" revision="android-9.0" />

  <remove-project name="android_system_extras" />
  <project path="system/extras" name="xingrz/android_system_extras" remote="github" revision="android-9.0" />

  <remove-project name="Recovery" />
  <project path="bootable/recovery" name="xingrz/android_bootable_recovery-fox" remote="github" revision="master" />

  <remove-project name="platform/external/elfutils" />
  <project path="external/elfutils" name="MoKee/android_external_elfutils" remote="github" revision="mkp" />

  <!-- Devices -->
  <project name="android_device_qcom_common" path="device/qcom/common" remote="TeamWin" revision="android-9.0" />
  <project name="platform/prebuilts/gcc/darwin-x86/arm/arm-eabi-4.8" path="prebuilts/gcc/darwin-x86/arm/arm-eabi-4.8" remote="aosp" revision="oreo-mr1-release" />
  <project name="platform/prebuilts/gcc/linux-x86/arm/arm-eabi-4.8" path="prebuilts/gcc/linux-x86/arm/arm-eabi-4.8" remote="aosp" revision="oreo-mr1-release" />

</manifest>
```