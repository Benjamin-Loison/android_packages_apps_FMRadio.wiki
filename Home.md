Note that I don't know (even in `Android.mk`) where I could modify compilation settings to avoid manually correcting these warnings.

```
$ mmma packages/apps/FMRadio
============================================
PLATFORM_VERSION_CODENAME=REL
PLATFORM_VERSION=11
TARGET_PRODUCT=aosp_arm
TARGET_BUILD_VARIANT=eng
TARGET_BUILD_TYPE=release
TARGET_ARCH=arm
TARGET_ARCH_VARIANT=armv7-a-neon
TARGET_CPU_VARIANT=generic
HOST_ARCH=x86_64
HOST_2ND_ARCH=x86
HOST_OS=linux
HOST_OS_EXTRA=Linux-6.2.0-35-generic-x86_64-Ubuntu-22.04.3-LTS
HOST_CROSS_OS=windows
HOST_CROSS_ARCH=x86
HOST_CROSS_2ND_ARCH=x86_64
HOST_BUILD_TYPE=release
BUILD_ID=RQ3A.211001.001
OUT_DIR=out
PRODUCT_SOONG_NAMESPACES=device/generic/goldfish device/generic/goldfish-opengl hardware/google/camera hardware/google/camera/devices/EmulatedCamera device/generic/goldfish device/generic/goldfish-opengl packages/apps/Bluetooth

[  0% 1/469] target thumb C++: libfmjni <= packages/apps/FMRadio/jni/fmr/libfm_jni.cpp
FAILED: out/target/product/generic/obj/SHARED_LIBRARIES/libfmjni_intermediates/libfm_jni.o
/bin/bash -c "PWD=/proc/self/cwd  prebuilts/clang/host/linux-x86/clang-r383902b1/bin/clang++ -I libnativehelper/include_jni
 -I frameworks/base/include/media -I packages/apps/FMRadio/jni/fmr -I out/target/product/generic/obj/SHARED_LIBRARIES/libfm
jni_intermediates -I out/target/product/generic/gen/SHARED_LIBRARIES/libfmjni_intermediates -I libnativehelper/include_jni 
-Isystem/core/libcutils/include -Isystem/core/libprocessgroup/include -D__LIBANDROIDICU_API__=1 -Iframeworks/av/media/libme
dia/include -Iframeworks/av/media/libmedia/include -Iframeworks/av/media/libstagefright/include -Iframeworks/av/media/ndk/i
nclude -Iframeworks/native/libs/binder/ndk/include_ndk -Iframeworks/native/libs/binder/ndk/include_platform -Ilibnativehelp
er/include_jni -Iout/soong/.intermediates/frameworks/av/media/libmedia/resourcemanager_aidl_interface-ndk_platform-source/g
en/include -Iframeworks/native/libs/binder/include -Isystem/core/base/include -Isystem/core/libcutils/include -Isystem/core
/libutils/include -Isystem/core/libbacktrace/include -Isystem/core/liblog/include -Isystem/core/libsystem/include -Isystem/
core/libprocessgroup/include -Iout/soong/.intermediates/frameworks/native/libs/binder/libbinder/android_arm_armv7-a-neon_sh
ared/gen/aidl -Iexternal/icu/libandroidicu/include -Iframeworks/av/media/libaudioclient/include -Iframeworks/av/media/libau
diofoundation/include -Isystem/media/audio/include -Iframeworks/av/media/libmediahelper/include -Iout/soong/.intermediates/
frameworks/av/media/libaudioclient/libaudioclient/android_arm_armv7-a-neon_shared/gen/aidl -Iframeworks/av/media/libmedia/a
idl -Iframeworks/native/headers/media_plugin -Iframeworks/native/headers/media_plugin/media/openmax -Iframeworks/av/media/l
ibstagefright/foundation/include -Isystem/libhidl/transport/token/1.0/utils/include -Isystem/libhidl/base/include -Isystem/
libhidl/transport/include -Isystem/libhwbinder/include -Iexternal/fmtlib/include -Iout/soong/.intermediates/system/libhidl/
transport/manager/1.0/android.hidl.manager@1.0_genc++_headers/gen -Iout/soong/.intermediates/system/libhidl/transport/manag
er/1.1/android.hidl.manager@1.1_genc++_headers/gen -Iout/soong/.intermediates/system/libhidl/transport/manager/1.2/android.
hidl.manager@1.2_genc++_headers/gen -Iout/soong/.intermediates/system/libhidl/transport/base/1.0/android.hidl.base@1.0_genc
++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/graphics/common/1.0/android.hardware.graphics.common@1.0_genc
++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/media/1.0/android.hardware.media@1.0_genc++_headers/gen -Iout
/soong/.intermediates/hardware/interfaces/graphics/bufferqueue/1.0/android.hardware.graphics.bufferqueue@1.0_genc++_headers
/gen -Iout/soong/.intermediates/hardware/interfaces/media/omx/1.0/android.hardware.media.omx@1.0_genc++_headers/gen -Iframe
works/native/libs/ui/include -Iframeworks/native/libs/ui/include_private -Iframeworks/native/libs/nativebase/include -Ifram
eworks/native/libs/nativewindow/include -Ihardware/libhardware/include -Isystem/bt/types -Iframeworks/native/libs/arect/inc
lude -Iframeworks/native/libs/math/include -Iout/soong/.intermediates/hardware/interfaces/common/aidl/android.hardware.comm
on-ndk_platform-source/gen/include -Iout/soong/.intermediates/hardware/interfaces/graphics/common/aidl/android.hardware.gra
phics.common-ndk_platform-source/gen/include -Iout/soong/.intermediates/hardware/interfaces/graphics/common/1.1/android.har
dware.graphics.common@1.1_genc++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/graphics/common/1.2/android.har
dware.graphics.common@1.2_genc++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/graphics/mapper/4.0/android.har
dware.graphics.mapper@4.0_genc++_headers/gen -Iframeworks/native/libs/gralloc/types/include -Iout/soong/.intermediates/fram
eworks/av/media/libmedia/libmedia_omx/android_arm_armv7-a-neon_shared/gen/aidl -Iout/soong/.intermediates/frameworks/av/med
ia/libmedia/libmedia/android_arm_armv7-a-neon_static/gen/aidl -Isystem/core/liblog/include -Iexternal/libcxx/include -Iexte
rnal/libcxxabi/include -D__LIBC_API__=10000 -Ibionic/libc/include -D__LIBM_API__=10000 -D__LIBM_API__=10000 -D__LIBDL_API__
=10000 -Iexternal/libcxxabi/include   -I system/core/include -I system/media/audio/include -I hardware/libhardware/include 
-I hardware/libhardware_legacy/include -I hardware/ril/include -I frameworks/native/include -I frameworks/native/opengl/inc
lude -I frameworks/av/include -isystem bionic/libc/include -isystem bionic/libc/kernel/uapi -isystem bionic/libc/kernel/uap
i/asm-arm -isystem bionic/libc/kernel/android/scsi -isystem bionic/libc/kernel/android/uapi -c  -fomit-frame-pointer -DANDR
OID -fmessage-length=0 -W -Wall -Wno-unused -Winit-self -Wpointer-arith -no-canonical-prefixes -DNDEBUG -UDEBUG -fno-except
ions -Wno-multichar -O2 -g -fno-strict-aliasing -Werror=date-time -Werror=pragma-pack -Werror=pragma-pack-suspicious-includ
e -fdebug-prefix-map=/proc/self/cwd= -D__compiler_offsetof=__builtin_offsetof -faddrsig -Werror=int-conversion -fexperiment
al-new-pass-manager -Wno-reserved-id-macro -Wno-unused-command-line-argument -fcolor-diagnostics -Wno-sign-compare -Wno-def
aulted-function-deleted -Wno-inconsistent-missing-override -Wno-c99-designator -ftrivial-auto-var-init=zero -enable-trivial
-auto-var-init-zero-knowing-it-will-be-removed-from-clang -ffunction-sections -fdata-sections -fno-short-enums -funwind-tab
les -fstack-protector-strong -Wa,--noexecstack -D_FORTIFY_SOURCE=2 -Wstrict-aliasing=2 -Werror=return-type -Werror=non-virt
ual-dtor -Werror=address -Werror=sequence-point -Werror=format-security -nostdlibinc -msoft-float -march=armv7-a -mfloat-ab
i=softfp -mfpu=neon  -Bprebuilts/gcc/linux-x86/arm/arm-linux-androideabi-4.9/arm-linux-androideabi/bin  -Wsign-promo -Wimpl
icit-fallthrough -D_LIBCPP_ENABLE_THREAD_SAFETY_ANNOTATIONS -Wno-gnu-include-next -fvisibility-inlines-hidden  -std=gnu++17
 -mthumb -Os  -fno-rtti -Wall -Werror -fPIC -DANDROID_STRICT -target armv7a-linux-androideabi10000   -Werror=int-to-pointer
-cast -Werror=pointer-to-int-cast -Werror=fortify-source -Werror=address-of-temporary -Werror=return-type -Wno-tautological
-constant-compare -Wno-tautological-type-limit-compare -Wno-reorder-init-list -Wno-implicit-int-float-conversion -Wno-int-i
n-bool-context -Wno-sizeof-array-div -Wno-tautological-overlap-compare -Wno-deprecated-copy -Wno-range-loop-construct -Wno-
misleading-indentation -Wno-zero-as-null-pointer-constant -Wno-deprecated-anon-enum-enum-conversion -Wno-deprecated-enum-en
um-conversion -Wno-string-compare -Wno-enum-enum-conversion -Wno-enum-float-conversion -Wno-pessimizing-move  -MD -MF out/t
arget/product/generic/obj/SHARED_LIBRARIES/libfmjni_intermediates/libfm_jni.d -o out/target/product/generic/obj/SHARED_LIBR
ARIES/libfmjni_intermediates/libfm_jni.o packages/apps/FMRadio/jni/fmr/libfm_jni.cpp"
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:28:26: error: unused parameter 'env' [-Werror,-Wunused-parameter]
jboolean openDev(JNIEnv *env, jobject thiz)
                         ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:28:39: error: unused parameter 'thiz' [-Werror,-Wunused-parameter]
jboolean openDev(JNIEnv *env, jobject thiz)
                                      ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:38:27: error: unused parameter 'env' [-Werror,-Wunused-parameter]
jboolean closeDev(JNIEnv *env, jobject thiz)
                          ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:38:40: error: unused parameter 'thiz' [-Werror,-Wunused-parameter]
jboolean closeDev(JNIEnv *env, jobject thiz)
                                       ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:48:26: error: unused parameter 'env' [-Werror,-Wunused-parameter]
jboolean powerUp(JNIEnv *env, jobject thiz, jfloat freq)
                         ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:48:39: error: unused parameter 'thiz' [-Werror,-Wunused-parameter]
jboolean powerUp(JNIEnv *env, jobject thiz, jfloat freq)
                                      ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:61:28: error: unused parameter 'env' [-Werror,-Wunused-parameter]
jboolean powerDown(JNIEnv *env, jobject thiz, jint type)
                           ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:61:41: error: unused parameter 'thiz' [-Werror,-Wunused-parameter]
jboolean powerDown(JNIEnv *env, jobject thiz, jint type)
                                        ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:71:23: error: unused parameter 'env' [-Werror,-Wunused-parameter]
jboolean tune(JNIEnv *env, jobject thiz, jfloat freq)
                      ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:71:36: error: unused parameter 'thiz' [-Werror,-Wunused-parameter]
jboolean tune(JNIEnv *env, jobject thiz, jfloat freq)
                                   ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:83:21: error: unused parameter 'env' [-Werror,-Wunused-parameter]
jfloat seek(JNIEnv *env, jobject thiz, jfloat freq, jboolean isUp) //jboolean isUp;
                    ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:83:34: error: unused parameter 'thiz' [-Werror,-Wunused-parameter]
jfloat seek(JNIEnv *env, jobject thiz, jfloat freq, jboolean isUp) //jboolean isUp;
                                 ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:109:43: error: unused parameter 'thiz' [-Werror,-Wunused-parameter]
jshortArray autoScan(JNIEnv *env, jobject thiz)
                                          ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:146:24: error: unused parameter 'env' [-Werror,-Wunused-parameter]
jshort readRds(JNIEnv *env, jobject thiz)
                       ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:146:37: error: unused parameter 'thiz' [-Werror,-Wunused-parameter]
jshort readRds(JNIEnv *env, jobject thiz)
                                    ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:161:39: error: unused parameter 'thiz' [-Werror,-Wunused-parameter]
jbyteArray getPs(JNIEnv *env, jobject thiz)
                                      ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:179:43: error: unused parameter 'thiz' [-Werror,-Wunused-parameter]
jbyteArray getLrText(JNIEnv *env, jobject thiz)
                                          ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:197:25: error: unused parameter 'env' [-Werror,-Wunused-parameter]
jshort activeAf(JNIEnv *env, jobject thiz)
                        ^
packages/apps/FMRadio/jni/fmr/libfm_jni.cpp:197:38: error: unused parameter 'thiz' [-Werror,-Wunused-parameter]
jshort activeAf(JNIEnv *env, jobject thiz)
                                     ^
fatal error: too many errors emitted, stopping now [-ferror-limit=]
20 errors generated.
[  0% 2/469] target thumb C++: libfmjni <= packages/apps/FMRadio/jni/fmr/fmr_core.cpp
FAILED: out/target/product/generic/obj/SHARED_LIBRARIES/libfmjni_intermediates/fmr_core.o
/bin/bash -c "PWD=/proc/self/cwd  prebuilts/clang/host/linux-x86/clang-r383902b1/bin/clang++ -I libnativehelper/include_jni
 -I frameworks/base/include/media -I packages/apps/FMRadio/jni/fmr -I out/target/product/generic/obj/SHARED_LIBRARIES/libfm
jni_intermediates -I out/target/product/generic/gen/SHARED_LIBRARIES/libfmjni_intermediates -I libnativehelper/include_jni 
-Isystem/core/libcutils/include -Isystem/core/libprocessgroup/include -D__LIBANDROIDICU_API__=1 -Iframeworks/av/media/libme
dia/include -Iframeworks/av/media/libmedia/include -Iframeworks/av/media/libstagefright/include -Iframeworks/av/media/ndk/i
nclude -Iframeworks/native/libs/binder/ndk/include_ndk -Iframeworks/native/libs/binder/ndk/include_platform -Ilibnativehelp
er/include_jni -Iout/soong/.intermediates/frameworks/av/media/libmedia/resourcemanager_aidl_interface-ndk_platform-source/g
en/include -Iframeworks/native/libs/binder/include -Isystem/core/base/include -Isystem/core/libcutils/include -Isystem/core
/libutils/include -Isystem/core/libbacktrace/include -Isystem/core/liblog/include -Isystem/core/libsystem/include -Isystem/
core/libprocessgroup/include -Iout/soong/.intermediates/frameworks/native/libs/binder/libbinder/android_arm_armv7-a-neon_sh
ared/gen/aidl -Iexternal/icu/libandroidicu/include -Iframeworks/av/media/libaudioclient/include -Iframeworks/av/media/libau
diofoundation/include -Isystem/media/audio/include -Iframeworks/av/media/libmediahelper/include -Iout/soong/.intermediates/
frameworks/av/media/libaudioclient/libaudioclient/android_arm_armv7-a-neon_shared/gen/aidl -Iframeworks/av/media/libmedia/a
idl -Iframeworks/native/headers/media_plugin -Iframeworks/native/headers/media_plugin/media/openmax -Iframeworks/av/media/l
ibstagefright/foundation/include -Isystem/libhidl/transport/token/1.0/utils/include -Isystem/libhidl/base/include -Isystem/
libhidl/transport/include -Isystem/libhwbinder/include -Iexternal/fmtlib/include -Iout/soong/.intermediates/system/libhidl/
transport/manager/1.0/android.hidl.manager@1.0_genc++_headers/gen -Iout/soong/.intermediates/system/libhidl/transport/manag
er/1.1/android.hidl.manager@1.1_genc++_headers/gen -Iout/soong/.intermediates/system/libhidl/transport/manager/1.2/android.
hidl.manager@1.2_genc++_headers/gen -Iout/soong/.intermediates/system/libhidl/transport/base/1.0/android.hidl.base@1.0_genc
++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/graphics/common/1.0/android.hardware.graphics.common@1.0_genc
++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/media/1.0/android.hardware.media@1.0_genc++_headers/gen -Iout
/soong/.intermediates/hardware/interfaces/graphics/bufferqueue/1.0/android.hardware.graphics.bufferqueue@1.0_genc++_headers
/gen -Iout/soong/.intermediates/hardware/interfaces/media/omx/1.0/android.hardware.media.omx@1.0_genc++_headers/gen -Iframe
works/native/libs/ui/include -Iframeworks/native/libs/ui/include_private -Iframeworks/native/libs/nativebase/include -Ifram
eworks/native/libs/nativewindow/include -Ihardware/libhardware/include -Isystem/bt/types -Iframeworks/native/libs/arect/inc
lude -Iframeworks/native/libs/math/include -Iout/soong/.intermediates/hardware/interfaces/common/aidl/android.hardware.comm
on-ndk_platform-source/gen/include -Iout/soong/.intermediates/hardware/interfaces/graphics/common/aidl/android.hardware.gra
phics.common-ndk_platform-source/gen/include -Iout/soong/.intermediates/hardware/interfaces/graphics/common/1.1/android.har
dware.graphics.common@1.1_genc++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/graphics/common/1.2/android.har
dware.graphics.common@1.2_genc++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/graphics/mapper/4.0/android.har
dware.graphics.mapper@4.0_genc++_headers/gen -Iframeworks/native/libs/gralloc/types/include -Iout/soong/.intermediates/fram
eworks/av/media/libmedia/libmedia_omx/android_arm_armv7-a-neon_shared/gen/aidl -Iout/soong/.intermediates/frameworks/av/med
ia/libmedia/libmedia/android_arm_armv7-a-neon_static/gen/aidl -Isystem/core/liblog/include -Iexternal/libcxx/include -Iexte
rnal/libcxxabi/include -D__LIBC_API__=10000 -Ibionic/libc/include -D__LIBM_API__=10000 -D__LIBM_API__=10000 -D__LIBDL_API__
=10000 -Iexternal/libcxxabi/include   -I system/core/include -I system/media/audio/include -I hardware/libhardware/include 
-I hardware/libhardware_legacy/include -I hardware/ril/include -I frameworks/native/include -I frameworks/native/opengl/inc
lude -I frameworks/av/include -isystem bionic/libc/include -isystem bionic/libc/kernel/uapi -isystem bionic/libc/kernel/uap
i/asm-arm -isystem bionic/libc/kernel/android/scsi -isystem bionic/libc/kernel/android/uapi -c  -fomit-frame-pointer -DANDR
OID -fmessage-length=0 -W -Wall -Wno-unused -Winit-self -Wpointer-arith -no-canonical-prefixes -DNDEBUG -UDEBUG -fno-except
ions -Wno-multichar -O2 -g -fno-strict-aliasing -Werror=date-time -Werror=pragma-pack -Werror=pragma-pack-suspicious-includ
e -fdebug-prefix-map=/proc/self/cwd= -D__compiler_offsetof=__builtin_offsetof -faddrsig -Werror=int-conversion -fexperiment
al-new-pass-manager -Wno-reserved-id-macro -Wno-unused-command-line-argument -fcolor-diagnostics -Wno-sign-compare -Wno-def
aulted-function-deleted -Wno-inconsistent-missing-override -Wno-c99-designator -ftrivial-auto-var-init=zero -enable-trivial
-auto-var-init-zero-knowing-it-will-be-removed-from-clang -ffunction-sections -fdata-sections -fno-short-enums -funwind-tab
les -fstack-protector-strong -Wa,--noexecstack -D_FORTIFY_SOURCE=2 -Wstrict-aliasing=2 -Werror=return-type -Werror=non-virt
ual-dtor -Werror=address -Werror=sequence-point -Werror=format-security -nostdlibinc -msoft-float -march=armv7-a -mfloat-ab
i=softfp -mfpu=neon  -Bprebuilts/gcc/linux-x86/arm/arm-linux-androideabi-4.9/arm-linux-androideabi/bin  -Wsign-promo -Wimpl
icit-fallthrough -D_LIBCPP_ENABLE_THREAD_SAFETY_ANNOTATIONS -Wno-gnu-include-next -fvisibility-inlines-hidden  -std=gnu++17
 -mthumb -Os  -fno-rtti -Wall -Werror -fPIC -DANDROID_STRICT -target armv7a-linux-androideabi10000   -Werror=int-to-pointer
-cast -Werror=pointer-to-int-cast -Werror=fortify-source -Werror=address-of-temporary -Werror=return-type -Wno-tautological
-constant-compare -Wno-tautological-type-limit-compare -Wno-reorder-init-list -Wno-implicit-int-float-conversion -Wno-int-i
n-bool-context -Wno-sizeof-array-div -Wno-tautological-overlap-compare -Wno-deprecated-copy -Wno-range-loop-construct -Wno-
misleading-indentation -Wno-zero-as-null-pointer-constant -Wno-deprecated-anon-enum-enum-conversion -Wno-deprecated-enum-en
um-conversion -Wno-string-compare -Wno-enum-enum-conversion -Wno-enum-float-conversion -Wno-pessimizing-move  -MD -MF out/t
arget/product/generic/obj/SHARED_LIBRARIES/libfmjni_intermediates/fmr_core.d -o out/target/product/generic/obj/SHARED_LIBRA
RIES/libfmjni_intermediates/fmr_core.o packages/apps/FMRadio/jni/fmr/fmr_core.cpp"
packages/apps/FMRadio/jni/fmr/fmr_core.cpp:83:26: error: unused parameter 'idx' [-Werror,-Wunused-parameter]
int FMR_chk_cfg_data(int idx)
                         ^
packages/apps/FMRadio/jni/fmr/fmr_core.cpp:282:19: error: unused variable 'j' [-Werror,-Wunused-variable]
    fm_s32 i = 0, j = 0;
                  ^
packages/apps/FMRadio/jni/fmr/fmr_core.cpp:489:21: error: unused variable 'i' [-Werror,-Wunused-variable]
    fm_s32 ret = 0, i, j;
                    ^
packages/apps/FMRadio/jni/fmr/fmr_core.cpp:490:24: error: unused variable 'cur_freq' [-Werror,-Wunused-variable]
    fm_softmute_tune_t cur_freq;
                       ^
packages/apps/FMRadio/jni/fmr/fmr_core.cpp:489:24: error: unused variable 'j' [-Werror,-Wunused-variable]
    fm_s32 ret = 0, i, j;
                       ^
packages/apps/FMRadio/jni/fmr/fmr_core.cpp:581:133: error: unused parameter 'NF_Space' [-Werror,-Wunused-parameter]
int FMR_scan_Channels(int idx, uint16_t *scan_tbl, int *max_cnt, fm_s32 band_channel_no, fm_u16 Start_Freq, fm_u8 seek_spac
e, fm_u8 NF_Space)
                                                                                                                           
         ^
packages/apps/FMRadio/jni/fmr/fmr_core.cpp:771:23: error: unused parameter 'idx' [-Werror,-Wunused-parameter]
int FMR_stop_scan(int idx)
                      ^
7 errors generated.
[  1% 5/469] target thumb C++: libfmjni <= packages/apps/FMRadio/jni/fmr/common.cpp
FAILED: out/target/product/generic/obj/SHARED_LIBRARIES/libfmjni_intermediates/common.o
/bin/bash -c "PWD=/proc/self/cwd  prebuilts/clang/host/linux-x86/clang-r383902b1/bin/clang++ -I libnativehelper/include_jni
 -I frameworks/base/include/media -I packages/apps/FMRadio/jni/fmr -I out/target/product/generic/obj/SHARED_LIBRARIES/libfm
jni_intermediates -I out/target/product/generic/gen/SHARED_LIBRARIES/libfmjni_intermediates -I libnativehelper/include_jni 
-Isystem/core/libcutils/include -Isystem/core/libprocessgroup/include -D__LIBANDROIDICU_API__=1 -Iframeworks/av/media/libme
dia/include -Iframeworks/av/media/libmedia/include -Iframeworks/av/media/libstagefright/include -Iframeworks/av/media/ndk/i
nclude -Iframeworks/native/libs/binder/ndk/include_ndk -Iframeworks/native/libs/binder/ndk/include_platform -Ilibnativehelp
er/include_jni -Iout/soong/.intermediates/frameworks/av/media/libmedia/resourcemanager_aidl_interface-ndk_platform-source/g
en/include -Iframeworks/native/libs/binder/include -Isystem/core/base/include -Isystem/core/libcutils/include -Isystem/core
/libutils/include -Isystem/core/libbacktrace/include -Isystem/core/liblog/include -Isystem/core/libsystem/include -Isystem/
core/libprocessgroup/include -Iout/soong/.intermediates/frameworks/native/libs/binder/libbinder/android_arm_armv7-a-neon_sh
ared/gen/aidl -Iexternal/icu/libandroidicu/include -Iframeworks/av/media/libaudioclient/include -Iframeworks/av/media/libau
diofoundation/include -Isystem/media/audio/include -Iframeworks/av/media/libmediahelper/include -Iout/soong/.intermediates/
frameworks/av/media/libaudioclient/libaudioclient/android_arm_armv7-a-neon_shared/gen/aidl -Iframeworks/av/media/libmedia/a
idl -Iframeworks/native/headers/media_plugin -Iframeworks/native/headers/media_plugin/media/openmax -Iframeworks/av/media/l
ibstagefright/foundation/include -Isystem/libhidl/transport/token/1.0/utils/include -Isystem/libhidl/base/include -Isystem/
libhidl/transport/include -Isystem/libhwbinder/include -Iexternal/fmtlib/include -Iout/soong/.intermediates/system/libhidl/
transport/manager/1.0/android.hidl.manager@1.0_genc++_headers/gen -Iout/soong/.intermediates/system/libhidl/transport/manag
er/1.1/android.hidl.manager@1.1_genc++_headers/gen -Iout/soong/.intermediates/system/libhidl/transport/manager/1.2/android.
hidl.manager@1.2_genc++_headers/gen -Iout/soong/.intermediates/system/libhidl/transport/base/1.0/android.hidl.base@1.0_genc
++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/graphics/common/1.0/android.hardware.graphics.common@1.0_genc
++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/media/1.0/android.hardware.media@1.0_genc++_headers/gen -Iout
/soong/.intermediates/hardware/interfaces/graphics/bufferqueue/1.0/android.hardware.graphics.bufferqueue@1.0_genc++_headers
/gen -Iout/soong/.intermediates/hardware/interfaces/media/omx/1.0/android.hardware.media.omx@1.0_genc++_headers/gen -Iframe
works/native/libs/ui/include -Iframeworks/native/libs/ui/include_private -Iframeworks/native/libs/nativebase/include -Ifram
eworks/native/libs/nativewindow/include -Ihardware/libhardware/include -Isystem/bt/types -Iframeworks/native/libs/arect/inc
lude -Iframeworks/native/libs/math/include -Iout/soong/.intermediates/hardware/interfaces/common/aidl/android.hardware.comm
on-ndk_platform-source/gen/include -Iout/soong/.intermediates/hardware/interfaces/graphics/common/aidl/android.hardware.gra
phics.common-ndk_platform-source/gen/include -Iout/soong/.intermediates/hardware/interfaces/graphics/common/1.1/android.har
dware.graphics.common@1.1_genc++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/graphics/common/1.2/android.har
dware.graphics.common@1.2_genc++_headers/gen -Iout/soong/.intermediates/hardware/interfaces/graphics/mapper/4.0/android.har
dware.graphics.mapper@4.0_genc++_headers/gen -Iframeworks/native/libs/gralloc/types/include -Iout/soong/.intermediates/fram
eworks/av/media/libmedia/libmedia_omx/android_arm_armv7-a-neon_shared/gen/aidl -Iout/soong/.intermediates/frameworks/av/med
ia/libmedia/libmedia/android_arm_armv7-a-neon_static/gen/aidl -Isystem/core/liblog/include -Iexternal/libcxx/include -Iexte
rnal/libcxxabi/include -D__LIBC_API__=10000 -Ibionic/libc/include -D__LIBM_API__=10000 -D__LIBM_API__=10000 -D__LIBDL_API__
=10000 -Iexternal/libcxxabi/include   -I system/core/include -I system/media/audio/include -I hardware/libhardware/include 
-I hardware/libhardware_legacy/include -I hardware/ril/include -I frameworks/native/include -I frameworks/native/opengl/inc
lude -I frameworks/av/include -isystem bionic/libc/include -isystem bionic/libc/kernel/uapi -isystem bionic/libc/kernel/uap
i/asm-arm -isystem bionic/libc/kernel/android/scsi -isystem bionic/libc/kernel/android/uapi -c  -fomit-frame-pointer -DANDR
OID -fmessage-length=0 -W -Wall -Wno-unused -Winit-self -Wpointer-arith -no-canonical-prefixes -DNDEBUG -UDEBUG -fno-except
ions -Wno-multichar -O2 -g -fno-strict-aliasing -Werror=date-time -Werror=pragma-pack -Werror=pragma-pack-suspicious-includ
e -fdebug-prefix-map=/proc/self/cwd= -D__compiler_offsetof=__builtin_offsetof -faddrsig -Werror=int-conversion -fexperiment
al-new-pass-manager -Wno-reserved-id-macro -Wno-unused-command-line-argument -fcolor-diagnostics -Wno-sign-compare -Wno-def
aulted-function-deleted -Wno-inconsistent-missing-override -Wno-c99-designator -ftrivial-auto-var-init=zero -enable-trivial
-auto-var-init-zero-knowing-it-will-be-removed-from-clang -ffunction-sections -fdata-sections -fno-short-enums -funwind-tab
les -fstack-protector-strong -Wa,--noexecstack -D_FORTIFY_SOURCE=2 -Wstrict-aliasing=2 -Werror=return-type -Werror=non-virt
ual-dtor -Werror=address -Werror=sequence-point -Werror=format-security -nostdlibinc -msoft-float -march=armv7-a -mfloat-ab
i=softfp -mfpu=neon  -Bprebuilts/gcc/linux-x86/arm/arm-linux-androideabi-4.9/arm-linux-androideabi/bin  -Wsign-promo -Wimpl
icit-fallthrough -D_LIBCPP_ENABLE_THREAD_SAFETY_ANNOTATIONS -Wno-gnu-include-next -fvisibility-inlines-hidden  -std=gnu++17
 -mthumb -Os  -fno-rtti -Wall -Werror -fPIC -DANDROID_STRICT -target armv7a-linux-androideabi10000   -Werror=int-to-pointer
-cast -Werror=pointer-to-int-cast -Werror=fortify-source -Werror=address-of-temporary -Werror=return-type -Wno-tautological
-constant-compare -Wno-tautological-type-limit-compare -Wno-reorder-init-list -Wno-implicit-int-float-conversion -Wno-int-i
n-bool-context -Wno-sizeof-array-div -Wno-tautological-overlap-compare -Wno-deprecated-copy -Wno-range-loop-construct -Wno-
misleading-indentation -Wno-zero-as-null-pointer-constant -Wno-deprecated-anon-enum-enum-conversion -Wno-deprecated-enum-en
um-conversion -Wno-string-compare -Wno-enum-enum-conversion -Wno-enum-float-conversion -Wno-pessimizing-move  -MD -MF out/t
arget/product/generic/obj/SHARED_LIBRARIES/libfmjni_intermediates/common.d -o out/target/product/generic/obj/SHARED_LIBRARI
ES/libfmjni_intermediates/common.o packages/apps/FMRadio/jni/fmr/common.cpp"
packages/apps/FMRadio/jni/fmr/common.cpp:104:20: error: unused parameter 'fd' [-Werror,-Wunused-parameter]
int COM_get_ps(int fd, RDSData_Struct *rds, uint8_t **ps, int *ps_len)
                   ^
packages/apps/FMRadio/jni/fmr/common.cpp:131:20: error: unused parameter 'fd' [-Werror,-Wunused-parameter]
int COM_get_rt(int fd, RDSData_Struct *rds, uint8_t **rt, int *rt_len)
                   ^
packages/apps/FMRadio/jni/fmr/common.cpp:157:20: error: unused parameter 'fd' [-Werror,-Wunused-parameter]
int COM_get_pi(int fd, RDSData_Struct *rds, uint16_t *pi)
                   ^
3 errors generated.
02:00:07 ninja failed with: exit status 1

#### failed to build some targets (4 seconds) ####
```