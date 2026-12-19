# reach — a cached reachability query for DMA-BUF buffers


<!-- payhip-funnel -->
> **▶ Get Linux Reach ready to use:** [Buy on Payhip — instant download](https://payhip.com/b/YS60n?utm_source=github&utm_medium=readme&utm_campaign=reach) · Support: amexsimoes@gmail.com
> Prefer building from source? This repo has you covered — see the install/build docs below.
<!-- /payhip-funnel -->

`reach` answers one question cheaply: **can this device reach this
chipmem buffer, and will the access be zero-copy or copied?**

It is a userspace cache over `DRM_IOCTL_PRIME_FD_TO_HANDLE`, justified
by measurement on Skylake-U / kernel 7.2.13:

| path | cost |
|---|---|
| `PRIME_FD_TO_HANDLE` warm | ~7 µs per call (median 7021–8390 ns) |
| `reach_query` cached | ~43 ns per call (mean 40–43 ns over 1000 runs) |

The ioctl does not cache in the way some sources describe: warm cost is
the same as cold. It also cannot distinguish zero-copy from copied
access — it returns a GEM handle whether the subsequent access is direct
or through a staging buffer. `reach` caches the reachability answer per
`(buffer, device)` pair and records the cost class once, so a hot path
pays the import once instead of per call.

## API

```c
#include "reach.h"

reach_t ans;
int rc = reach_query(buf, device_fd, &ans);   /* first call: one import */
reach_query(buf, device_fd, &ans);            /* subsequent: ~43 ns */

switch (ans) {
case REACH_YES_ZERO_COPY: /* GPU reads/writes the caller's pages */
case REACH_YES_COPY:      /* GPU access goes through a staging buffer */
case REACH_NO:            /* device cannot reach this buffer */
case REACH_UNKNOWN:
}
reach_invalidate(buf, device_fd) drops one cached pair;
reach_reset() clears the cache. Invalidate when a backend gains or
loses zero-copy capability (e.g. Rusticl gaining
cl_khr_external_memory_dma_buf).


What this is not
Not a restored kernel primitive. The reachability primitive already
exists — it is the import ioctl. What reach adds is (a) a cache,
because the ioctl is ~7 µs even warm, and (b) a cost-class answer,
because the ioctl returns a handle without saying whether the access
will be direct or copied.

If a future kernel makes PRIME_FD_TO_HANDLE cheap and
cost-class-observable, reach should be deleted.

Audit
docs/audit/0001-reachability.md — every claim is closed by a
measurement: the ioctl is expensive warm and cold, it does not
distinguish cost class, a cached query is sub-microsecond, and the
cache does not grow per call.

Build
bash
make check      # builds libreach.a and runs tests/t_reach
make run-test   # first query pays the import; cached queries are sub-us
Environment
Fedora 43, kernel 7.2.13, Skylake-U HD 520, i915, /dev/dri/renderD128.
Depends on chipmem (vendored from the-level).





%changelog
* Wed Nov 12 2026 Americo Simoes <amexsimoes@gmail.com> - 0.1.0-1
- Initial package.
EOF

## License

Reach is distributed under the Reach Source-Available Licence 1.0 (`LicenseRef-Reach-Source-Available-1.0`). Individuals may use it freely, including on Linux; Linux distributions must obtain the author's prior written permission to package or redistribute it. See `LICENSE` and `LICENSING.md`.

## Install

### Build from source

```sh
git clone https://github.com/SimoesCTT/reach.git
cd reach
sudo apt install build-essential pkg-config libdrm-dev ocl-icd-opencl-dev opencl-headers
make
make check
```

### Packages

Author-published Linux packages (dnf/zypper repository) are being set up at
<https://github.com/SimoesCTT/packages>. These are published by the author
directly; Linux distributions (including Fedora/Copr and openSUSE) may not
package or redistribute this software without prior written permission, per
the licence in `LICENSE` (see `LICENSING.md` where present). Individual use
is permitted under that licence.
