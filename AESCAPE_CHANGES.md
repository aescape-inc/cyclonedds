# Aescape Changes

## v0.10.5-aescape1

- Cherry-picked `d8cfcc1cbe` (PR [eclipse-cyclonedds/cyclonedds#2163](https://github.com/eclipse-cyclonedds/cyclonedds/pull/2163)): use a saturating counter in `ddsrt_init`/`ddsrt_fini` to prevent reference counter overflow after ~26 days of continuous uptime.
- Root cause tracked in PI-1175, PLAT-1920, PLAT-2312.
