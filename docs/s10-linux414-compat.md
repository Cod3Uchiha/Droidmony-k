# Galaxy S10 Linux 4.14 compatibility investigation

Target device: Samsung Galaxy S10 SM-G973U, Snapdragon 855 / Adreno 640, Android 12 (API 31), arm64-v8a, Linux 4.14.190.

This branch is an isolated investigation. It does not change the release branch or claim that Linux 4.14 is supported.

## Confirmed project constraint

The project README currently states that Android 12 and Linux 4.19 or newer are required. The target device therefore falls below the documented kernel baseline.

## Reported startup symptoms

The supplied device log was reported to contain:

- `SetKernelPerm` failing with an unsupported-device message.
- Sandbox initialization / entry failing.
- Android refusing several runtime system calls.
- HarmonyOS SceneBoard's `MainAbility` timing out during startup.
- A reported stack involving `pread()` while extracting ZIP resources.

These observations need to be reproduced against a clean log captured from the exact APK and runtime revision used on the phone. A SceneBoard timeout is a symptom, not proof that `pread()` itself is defective.

## Implemented on the experimental branch

- Added a non-destructive fixed-address mapping fallback for kernels without `MAP_FIXED_NOREPLACE` (Linux 4.17+). The fallback first reserves the requested range and only then replaces that reservation with `MAP_FIXED`; it never uses `MAP_FIXED` on an unowned range.
- Added a `/proc/<pid>/stat` polling fallback when `pidfd_open` is unavailable or denied. It records process start time to avoid treating a recycled PID as the original process.
- Applied the mapping fallback to the shared arena and fixed-address ELF loading.
- The app's experimental minimum is now Linux 4.14, matching this compatibility target.

These changes are not yet confirmed on the SM-G973U. Build and runtime tests remain required before calling the device supported.

## Compatibility work plan

1. Record the exact APK version, runtime commit, ABI, kernel release, SELinux state, and whether Shizuku is connected.
2. Trace the `SetKernelPerm` implementation and its callers. Determine whether it expects a privileged kernel interface, a proc/sys node, or a permission change that an ordinary app cannot perform. Do not silently skip a required security operation.
3. Trace the syscall dispatcher and identify each rejected syscall by its actual AArch64 syscall number and call site. Do not infer syscall names from log labels alone.
4. Audit the `pread64` / `pread` path and ZIP extraction error handling. Capture return values and errno at the failing call.
5. Audit the existing `madvise` compatibility workaround before changing it. Preserve the workaround until device-specific testing proves a replacement safe.
6. Separate unsupported host-kernel features from Android SELinux/seccomp restrictions. A userspace fallback is acceptable only where it preserves the required semantics and isolation.
7. Add feature detection and explicit diagnostics. Do not spoof the kernel release or simply lower the minimum-version check.
8. Build and test an experimental APK on the SM-G973U. Keep the production branch unchanged until startup, sandbox isolation, storage, graphics, and process lifecycle tests pass.

## Current conclusion

The upstream README's Linux 4.19 minimum is the baseline for the unmodified project. This branch adds fallbacks for the two identified kernel-version dependencies (fixed non-replacing mappings and pidfd process monitoring), but does not bypass Android permissions, SELinux, or seccomp. The reported `SetKernelPerm` message was not located in the app/runtime files inspected so far; it still needs to be matched to the exact installed APK/runtime version.

The branch must pass CI and then be tested on the SM-G973U. In particular, verify container creation, process exit cleanup, ELF loading, sandbox isolation, storage extraction, graphics startup, and repeat startup. Until those tests pass, this is an experimental compatibility implementation, not a confirmed device fix.
