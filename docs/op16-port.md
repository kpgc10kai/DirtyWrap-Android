# OnePlus 16 (PYB110) port notes

Status: **stopped by owner** after it was found blocked by the OP16 kernel
(2026-12-20 JST).  The first
read-only checks found that the running kernel has kTLS disabled, so the
DirtyWrap primitive cannot be triggered on this firmware.  This is a
separate research branch, `port/op16`; no Shark-en code change and no release.

## Target

```text
model       OnePlus 16 / PYB110
device      OP64E1L1
build       PYB110_17.0.2.301(CN01)
kernel      6.18.21-android17-5-g5489049a8442-ab16881216-4k
KMI         android17-6.18
slot        _a (both sys.boot_completed and Android verified on 2026-12-19)
manager     KernelSU present; DirtyWrap does not require it
```

## Static findings

- The fork matched upstream `HoneyWhiteCloud/DirtyWrap-Android` at
  `bd601e7` when this branch was created.  No OP16-specific changes existed.
- This is DirtyWrap (CVE-2026-145930), a kTLS `sk_msg_clone()` cursor-wrap
  page-cache write, not CVE-2026-143204 / issue #203.
- Upstream fixes listed by the research notes: 6.1.195 / 6.6.165 /
  6.12.122 / 6.18.68 / 7.3.9 / 7.4-rc6.  OP16's 6.18.21 is older, so it is
  a candidate, not proof of vulnerability: an OEM backport must be checked.
- The binary embeds a `dfroot-android17-6.18.ko` (11,056 bytes, vermagic
  reference `6.18.32-4k-g47cc22554442-dirty`).  Upstream says only the
  android15-6.6 module has been validated on hardware; the 6.18 module has
  not.
- DirtyWrap is memory-only; reboot restores page cache, removes the LKM
  and returns SELinux to Enforcing.  The full chain temporarily sets
  SELinux Permissive and loads an LKM, so it is more invasive than the
  normal Shark-en profile chains.
- Chain prerequisites from the upstream README: uid-2000 adb shell,
  kTLS (`tls`) loaded, log buffer not Off, SELinux
  crash_dump/vendor_modprobe path, and module-signature enforcement not
  forced.  Existing OEM SELinux hooks are patched when present.

## Read-only checks to do first (OP16 connected)

```text
getprop ro.product.model / ro.product.device / ro.build.display.id
getprop ro.build.fingerprint / ro.build.version.security_patch
uname -r
getenforce
cat /proc/modules | grep '^tls '
getprop persist.log.tag
ls -l /system/bin/iptables /system/bin/ip6tables /system/bin/iptables-restore
ls -l /system/bin/crash_dump64 /apex/com.android.runtime/bin/crash_dump64
ls -l /system/lib64/libc++.so
```

Also inspect the vendor security patch / upstream backport status and, if
available, the kernel config for `CONFIG_TLS`, SELinux and module-signature
settings.  No writes or resets without an approved test window.

## Read-only result (2026-12-20 JST): blocker

Device was connected as serial `3B16A400FJ000000`.  All checks below were
read-only; the device was not modified and not rebooted.

```text
model PYB110, device OP64E1L1, Android 17 / SDK 37
build PYB110_17.0.2.301(CN01), patch 2026-12-01
kernel 6.18.21-android17-5-g5489049a8442-ab16881216-4k
slot _a
adb shell: uid=2000, context=u:r:shell:s0
su -c id: uid=0, context=u:r:ksu:s0
getenforce: Enforcing
persist.log.tag: (empty, not Off)
zcat /proc/config.gz | grep -i CONFIG_TLS:
  # CONFIG_TLS is not set
```

There is no `tls` entry in `/proc/modules`, no `/sys/module/*tls*`, and no
`*tls*` module file under `/vendor/lib/modules`, `/vendor_dlkm/lib/modules`
or `/system/lib/modules`.  The kernel configuration does have
`CONFIG_SECURITY_SELINUX_DEVELOP=y`, `CONFIG_RANDSTRUCT_NONE=y` and module
signing (with no `CONFIG_MODULE_SIG_FORCE` line seen), but those do not help
without the kTLS subsystem that DirtyWrap abuses.

Other observed paths: `/system/bin/iptables` (with `ip6tables` and
`iptables-restore` symlinks), `/apex/com.android.runtime/bin/crash_dump64`
(not `/system/bin/crash_dump64`), `/system/lib64/libc++.so`, and the
`libstagefright_aidl_bufferpool2.so` / `libbinderdebug.so` /
`libstagefrighthw.so` vendor candidates are present.  The source already
uses the `/apex/com.android.runtime/bin/crash_dump64` path.

**Conclusion:** DirtyWrap cannot run on this OP16 firmware because its
required kTLS kernel feature is not compiled in.  A port would require a
kernel with CONFIG_TLS (or a different vulnerability primitive), not just
user-space changes.  No exploit binary was pushed or executed.

## First run (only after the read-only checks)

1. Push `files/dw_netd_root_full` to `/data/local/tmp/dw_netd_root_full`.
2. Start with a non-destructive probe/read-only sanity check.  Do not run
   the LKM path until the target checks above look compatible.
3. Capture the full output and logcat.  The tool is probabilistic and may
   retry page-cache writes.
4. After any failed run or reboot, confirm Enforcing and inspect the state
   before another attempt.
5. If it works end to end, repeat enough clean-boot runs for stability
   before considering any app integration.  No support promise, no
   Shark-en integration decision yet.

## Current blocker

`adb devices` lists no OP16.  Connect the device and verify its serial before
the read-only checks.
