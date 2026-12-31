# Linux wireless core and driver submodules

This repository is the history-preserving submodule for the Linux
cfg80211/mac80211 core that the host build compiles.  The Realtek drivers are
tracked in the nested `drivers` submodule
(`FreeBSD-WiFi/linux-wireless-drivers`).

The imported core follows Linux mainline `v7.3-rc2`, tag commit
`df2908090cda368b01ff43709f51890076c56157`, with the selected paths preserved
from the Linux tree.  The source is not clang-formatted.  Local changes are
limited to the submodule layout and the driver host-port delta described
below.

## Scope

| Path | Content | Files |
|---|---|---:|
| `net/wireless/` | cfg80211 source directory | 45 |
| `net/mac80211/` | mac80211 source directory | 96 |
| `lib/math/reciprocal_div.c`, `lib/crypto/aes.c`, `lib/crypto/fips-aes.h` | Linux library helpers linked by the GPL core | 3 |
| `include/` | the Linux header closure the tracked sources actually include (list: `../manifests/linux-wireless-headers.txt`) | 76 |
| `drivers/` | nested rtw88 driver submodule | 98 |
| `README.md` | this host-project description | 1 |

Only the source files listed in `manifests/linux-wireless.sources` are linked
into the host core.  The rtw88 files listed in `manifests/rtw88.sources` and
the two chip manifests are compiled into a loadable driver shared object.
The 18 additional GPL headers that shadow the BSD LinuxKPI face live
separately in [`../linuxkpi-gpl/`](../linuxkpi-gpl/README.md).

The core repository carries no `COPYING` file.  The project's GPL-2.0 text is
[`../linuxkpi-gpl/COPYING`](../linuxkpi-gpl/COPYING).

## Host-port deltas

The only functional local delta is in the nested driver repository:
`drivers/net/wireless/realtek/rtw88/usb.h` raises the USB TX aggregation
buffer from 20 KiB to 40 KiB.  It was explicitly approved for the host port
on 2026-12-27 and is recorded in
[`../docs/PATCH-POLICY.md`](../docs/PATCH-POLICY.md).

| File | Symbol | Base import | Local value | Recorded reason |
|---|---|---|---|---|
| `drivers/net/wireless/realtek/rtw88/usb.h` | `RTW_USB_MAX_XMITBUF_SZ` | `(1024 * 20)` | `(1024 * 40)` | Host mac80211 A-MSDU frames are multi-kilobyte; a 40 KiB buffer lets the RTL8822B three-descriptor USB aggregator carry three maximum-size A-MSDUs per URB.  The per-chip `usb_tx_agg_desc_num = 3` limit is unchanged. |

The RTL8822B `usb_tx_agg_desc_num` is the hardware parser limit, not a tuning
ceiling: HalMAC accepts at most three descriptors per bulk transfer.  With the
500 us host TX hold feeding A-MSDUs to the driver and the buffer raised from
20 KiB to 32 KiB, the single-stream average rose from 1.22 to 2.36 frames per
USB TX transfer; the 128-stream counters then measured 2.39 at 32 KiB and 2.45
at 40 KiB.  On the host station's 5 GHz RTL8822BU path the maximum 15 s
aggregate upload observed was 234 Mbit/s receiver with 128 TCP streams,
`--ba-mode always`, the 500 us hold and three descriptors; the 32 KiB and
40 KiB builds both reached 234 Mbit/s.  The link-limited single-stream result
stayed around 53-56 Mbit/s and host CPU was not saturated, so the extra buffer
headroom improves USB batching rather than the AP/TCP-limited peak.  Raw bench
runs live outside the repository.

## Build layout

The host executable links the cfg80211/mac80211 core and LinuxKPI, but not the
driver.  The driver repository is compiled into per-driver shared objects
(currently `rtw88.so`) under the build directory's `drivers/` subdirectory,
next to the host executable.  The host loads all `*.so` modules from that
directory at start-up; `WIFI_DRIVER_DIR` or `--driver-dir` selects another
directory.  The module API and ownership callbacks are in
`host/wifi_driver_plugin.h`.

The current rtw88 module is built from `manifests/rtw88.sources` and
`manifests/rtw88-8822b.sources`/`manifests/rtw88-8821c.sources`; the core is
built from `manifests/linux-wireless.sources`.

## Licence

The cfg80211/mac80211 sources are GPL-2.0.  The rtw88 files are
`GPL-2.0 OR BSD-3-Clause` per file; the host binaries link them against the
GPL cfg80211/mac80211 core, so the resulting binary carries GPL-2.0
obligations.  The project's GPL-2.0 text is in
[`../linuxkpi-gpl/COPYING`](../linuxkpi-gpl/COPYING); see the root
`LICENSES.md`, `docs/LICENSE-BOUNDARY.md` and `tools/check-license.sh`.

## Updating

The regeneration procedure is in
[`../docs/FILTER-LINUX-WIRELESS.md`](../docs/FILTER-LINUX-WIRELESS.md).  In
short:

1. Regenerate the filtered core and driver history repositories at the new
   Linux tag.
2. Update the core repository and its nested `drivers` submodule pointer.
3. Re-evaluate and reapply the driver host-port delta; do not add a
   clang-format pass.
4. Update the header list (`manifests/linux-wireless-headers.txt`), the source
   manifests, `docs/PINS.md` and the repository pins in one change.
5. Run `make check-static` and a host build.

The frozen core manifest is `../manifests/linux-wireless.sources`; the licence
gate is `../tools/check-license.sh` and the documentation index is
`../docs/`.
