Unofficial build of the Ubuntu 26.04 package `intel-opencl-icd` 26.05.37020.3-1 with one patch.

The patch fixes a GPU hang on Linux with the i915 kernel driver. The hang occurs when the kernel releases idle GPU
buffers during memory reclaim and the process then uses the GPU again. i915 releases the buffers only when the host
has free swap space. Reclaim also runs on a host with much available memory, because the page cache fills the RAM.
Without this package, `EnableDirectSubmission=0` with `NEOReadDebugKeys=1` avoids the hang, but requests are slower.

- Base: Intel compute-runtime 26.05.37020.3 and the Ubuntu packaging of 26.05.37020.3-1.
- Change: `ulls-residency-fix.patch` only. It lists all resident buffers at each start of the submission ring.
- For: Ubuntu 26.04 amd64, with the compiler packages of Ubuntu (libigc2 2.28.4).
- Tested hardware: Intel Arrow Lake integrated GPU (0x7d51), kernel 7.0.
- Not tested: other hardware, concurrent requests, more than one GPU context, the copy engine, Level Zero.
  Level Zero applications (`libze-intel-gpu1`) are not changed by this release.
- Updates: apt does not replace this version with Ubuntu updates of the same upstream version. A newer upstream
  version from Ubuntu replaces it without the fix; `sudo apt-mark hold intel-opencl-icd` prevents this. apt holds
  back newer upstream versions of libigc2 (2.28.4 needed). To go back: `sudo apt-mark unhold intel-opencl-icd`,
  then `sudo apt install --allow-downgrades intel-opencl-icd=26.05.37020.3-1`.
- Not affiliated with Intel or Ubuntu. No warranty. License: MIT.
