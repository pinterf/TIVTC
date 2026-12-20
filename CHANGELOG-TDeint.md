## TDeint
**v1.13 (unreleased)**

- Add metric=2 option - diagonal combing detection (extends metric=1)

**v1.12 (20260816) - pinterf**

- Fix #62: regression in SSE4.1 and AVX2 implementation for slow=1 and slow=2 (buildDiffMapPlane_Planar from TDeinterlace::subtractFields1/2) 

**v1.11 (20260304) - pinterf**

+ Add SSE4.1 and AVX2 implementation for slow=1 and slow=2 (buildDiffMapPlane_Planar from TDeinterlace::subtractFields1/2) 

**v1.10 (20250519) - pinterf**

- Fix #57: TDeint emtn parameter to expect the same frame count as the original for mode 1.

**v1.9 (20231209) - pinterf**

- Fix C reference code of YUY2+luma-only: check_combing_c_Metric1 metrics
  Probably no one had problems with it on Intel, since it's implemented in SSE2 as well.

**v1.8 (20201214) - pinterf**

- Fix: TDeint: ignore parameter 'chroma' and treat as false for greyscale input


**v1.7 (20200921) - pinterf**

- Fix: TDeint: crash when edeint is a 10+ bit clip

**v1.6 (20200611) - pinterf**

- Frame hints 10-16 bits
- Proper 16 bit combing detection

**v1.5 (20200513) - pinterf**

- Fix: mode=2 10-16 bit green screen
- Fix: mode=2 right side artifact regression in v1.4 (SSE2)

**v1.4 (20200512) - pinterf**

- 10-16 bit support
- Greyscale support
- Minor fixes on non-YV12 support
- fix crash when mode=2 and map>=3 and slow>0
- much more code clean and refactor

**v1.3 (20200508)**

- Add YV411 support, now all 8 bit planar YUV formats supported (except on debug display modes)
- more code clean and refactor
- Give error on greyscale or 10+ bit videos

**v1.2 (20200505)**

- Add AviSynth+ V8 interface support: passing frame properties
- Add planar YV16 and YV24 color spaces (The Big Work)
  result: YV16 output is identical with YUY2 (but a bit slower at the moment)
- Fix mode=0 for yuy2 (asm code was completely off)
- Fix mode=0 (general), luma was never processed in CheckedComb
- Fix crash with AviSynth+ versions (in general: when frame buffer alignment is more than 16 bytes)
- TDeint: refactor, code clean, c++17 conformity, keep C and SSE2
- Inline assembler code ported to intrinsics and C code. 
- Add some more SSE2 (MMX and ISSE code removed)
- x64 version is compilable!
- Add ClangCL, and XP configurations to the solutions.

