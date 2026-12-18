# PSP Optimisation

I see a lot of developers streaming into the PSP with the advent of LLM-assisted and vibecoded programming. The enthusiasm is great, and I am happy to see that.
But there are a lot of platform specifics that neither a new developer nor an LLM will be appropriately equipped for.

From my experience, and from what I see of recent ports, LLMs make several core misunderstandings of how the PSP should be optimised for, either due to lack of knowledge or modern assumptions. This is a working document and I've written it myself; you may read it for your own benefit or just pass it to an LLM. Either way, the quality of your PSP software should improve.

## Hardware

As any quick search will tell you, the PSP has a 333MHz MIPS CPU called Allegrex, 32 / 64MB RAM and a GPU called the GE with 2MB RAM. Both GE and bus are clocked at exactly half the CPU speed, so at 333MHz, bus and GPU are 166MHz.

Or is that really it? The PSP has several other hardware features that LLMs are typically not aware of.
1. **VRAM** is actually increased to **4MB** on PSP-2000 onwards, coinciding with the doubling of main RAM to 64MB. This can be [accessed by homebrew](https://github.com/mcidclan/psp-undocumented-sorcery/tree/main/edram-0x400000) and apps like DaedalusX64 and OOT-psp do so.
2. The PSP has a second 333MHz CPU called the **Media Engine**. This is effectively the same chip as Allegrex, except without a VFPU. It has its own 2MB (PSP-1000) / 4MB (PSP-2000+) RAM.
3. Within the ME, there is a chip called the **Virtual Mobile Engine** (VME). This is adapted directly from Sony's early 2000s Walkmans; it is a reprogrammable and highly efficient chip.
4. The PSP's **VFPU** is essential to 3D performance. It performs supported math operations up to 8x faster than Allegrex alone, and is well documented with a wide range of features.
5. The PSP also has 16KB of scratchpad (SRAM). This can be used to modestly alleviate CPU cache pressure but should be treated situationally.
6. The PSP also has encryption and cryptography hardware called Kirk and Spock, after Star Trek. This is useful if you are hashing, eg. SHA1, and is nicer than a CPU implementation in software.

So there are in fact several important areas that a naive application will not be aware of. It is important to be aware of them; an additional 2MB VRAM and a second high performance CPU lie entirely in the dark to most developers.

You can substantially improve the performance of your application by thinking of the PSP as **three active pipelines**; _CPU_ (Allegrex + VFPU), _Media Engine_ (ME + VME) and _GE_ (GPU). Some simple rules:

- __If it can be done on the GE, do it.__ The GE will *always* perform faster in hardware than any of the processors can in software. Accept approximations on GE whenever you can.
- If it can be done in parallel, __use the ME__. The ME is wonderful for asynchronous processing, being effectively a second Allegrex. Don't leave it empty.
- If your ME task involves repetitive arithmetic, __use the VME__. Its reconfigurable architecture allows you to chain arithmetic operations together in hardware rather than perform them in software.

## Media Engine & VME

This deserves its own section. The Media Engine really is just a slightly cut version of the main CPU, and many new developers are entirely unaware of it. In commercial games, they were exposed only through a high level abstraction; developers were not allowed to write custom code to it. That is not so anymore! Developers can use the original libraries to cheaply decode media such as ATRAC audio and h264 video - and save a lot of CPU time - but also write custom code.

Tasks that can be performed in parallel gain huge performance this way. GBAdhoc has a good example; instead of rendering the emulated GBA screen on Allegrex, it hands the graphics over to ME, so that it can render the previous frame while Allegrex is already preparing the next one. This costs 1 frame of input latency as it is "behind" by 1 frame, but rendering time in Advance Wars improved from 12.5ms to 5.9ms - over 100% faster performance. An LLM-generated document about this technique was published by the developer and is [available to read here](https://gbadhoc.rayquaza.ca/docs/media-engine-renderer/). Similarly, OOT-PSP now also [performs parallel texture conversion on the ME](https://github.com/z2442/oot-PSP/commit/b6c4ce289290447c9de12c133f5414d979e1afd6) based on mcidclan's gu-shared-list code.

The lesson is to think in terms of pipelines, not functions. The ME is very useful when it can perform substantial work that is decoupled from Allegrex's immediate task. mcidclan's [Media Engine custom core](https://github.com/mcidclan/psp-media-engine-custom-core) is currently the most useful library for providing access to the ME.

### VME

The VME is only recently becoming understood, but it's a very versatile piece of hardware. It's an efficient reprogrammable CGRA with a 24-bit bus and 4 PEs (processing elements). Its usage is potentially far more interesting than just media! As mcidclan has discovered, these PEs can be reprogrammed to perform virtually any repetitive arithmetic. In his experiments, he found ways of using the VMEs for texture processing, neural networks and matrix multiplication. His [VME samples](https://github.com/mcidclan/psp-virtual-mobile-engine-ext) are available here, and his [overview](https://github.com/mcidclan/re-engineered/blob/main/vme-cracking-the-unknown/cracking-the-unknown-the-quest-for-the-vme-v2.0.md) is a useful working history of the VME.

He developed a fantastic toolkit for programming the VME called [VME2 Next Level](https://github.com/Th6uD1nk/vme2-next-level) that is, in my opinion, a must-have for any PSP developer looking to push the hardware. It has a whole array of host tools that let you develop, debug and check VME code on your PC. I used it for Star Fox 64 ([see here](https://github.com/TheMrIron2/sf64-psp/pull/8)), and I cut down the ME's audio processing time from 7ms to 5ms just by moving the envelope mixer from the ME to the VME. It's enormously powerful when it is configured correctly and is given a suitable workload; it should absolutely be considered as a valuable accelerator for any work being performed by the Media Engine.

The primary caution is setup cost. The VME is not suited to accelerating little individual pieces. It can perform the arithmetic in hardware very fast, but that gain can be erased by transfer and setup costs. Give it a pipeline.

## Scratchpad

The PSP's 16KB scratchpad (SRAM) has historically been ignored by homebrew developers, and for good reason. TyRaNiD's Naked PSP presentation from 2006 calls it "pretty useless" without elaboration, and you will find it is only situationally faster than main RAM.

It is so poorly documented that, until 2026, PSPSDK had a bug where it was assumed you needed `THREAD_ATTR_SCRATCH_SRAM` to access it. This attribute never existed in any firmware. Calling it will return an invalid attribute error. This was just a homebrew bug that existed since [2005](https://lukasz.dk/mirror/forums.ps2dev.org/viewtopic0c6f.html?t=3452), erroneously added to PSPSDK and fell under the radar for 21 years because few people ever tried it. Ignore this attribute and write directly to [0x100000](https://lukasz.dk/mirror/forums.ps2dev.org/viewtopic6167.html?t=12125).

The answer is simply because it's nearly impossible to find a good use for it. Nearly! [Animal Forest](https://github.com/bruder-grimm/animal_forest_psp/blob/main/runtime/src/spram.c) and [Star Fox 64](https://github.com/TheMrIron2/sf64-psp/commit/a0a71aefcc6756de41a4200789b0ed8911e531e0) have used it to alleviate instruction cache pressure, which produces in Star Fox's case about 2% faster performance by placing a few KB of functions in SRAM. It was slower in every test as a data cache substitute. I would recommend only using this if you are noticing icache pressure and want to earn a small performance gain, or would like to experiment with using it.

## VFPU

The PSP's VFPU is essential to good optimisation. Use of the VFPU should be considered non-negotiable for just about any application concerned with 3D performance.

It has 128 32-bit registers - arranged as eight 4x4 matrices - and supports arithmetic, dot products, matrix multiplication, transformation, trigonometry and various data operations. This allows the PSP to perform calculations in far fewer instructions than the CPU alone. It should be noted that the VFPU is a coprocessor of Allegrex, not a separate processor; further, the GE has its own T&L pipeline, so it may be useful to perform some tasks on the GPU directly. However, on work that is local to Allegrex, it is enormously faster.
Star Fox 64 PSP gained an 8.8x speedup on matrix multiplication by applying the VFPUs instead of performing the maths scalar, reducing what was a 112.5ms scene in early development to 46.6ms - a 2.5x boost in framerate. 4x4 matrix multiplication requires 112 instructions on Allegrex; the VFPU can perform it in 1.

Developers do not need to implement everything from scratch. PSPSDK contains VFPU-enabled routines in [pspgum_vfpu.c](https://github.com/pspdev/pspsdk/blob/master/src/gum/pspgum_vfpu.c), which provides useful examples of matrix manipulation, scaling and rotation. The [n64psp](https://github.com/TheMrIron2/n64psp/tree/main/src) library contains adapted VFPU routines based on DaedalusX64 which are tailored for N64 code, but are generally applicable.

Do **not** assume that the compiler will convert maths to the VFPU. If you do, lots of slow scalar code will sneak in. You'll need to do it yourself - it's worth it. 

### VFPU Memory

The VFPU is not limited to this set of mathematical applications. One example of particular note is DaedalusX64's "VFPU memcpy" routine. Normal MIPS code might copy 16 bytes using 8 instructions - four 32-bit loads and four 32-bit stores. The VFPU can do this in just two:

```
lv.q C000, 0(a1)    # Load 16 bytes from source
sv.q C000, 0(a0)    # Store 16 bytes to destination
```

Each register holds four 32-bit elements, so one instruction transfers 16 bytes. Both instructions require 16-byte-aligned memory addresses. Despite being a floating-point coprocessor, the VFPU doesn't actually perform any floating-point calculations here. The load/store instructions simply transfer the underlying bits.
This makes the technique useful for arbitrary data, not just vectors or matrices.

This technique typically improves performance but is workload dependent. DaedalusX64 itself notes that for operations that are too small or with no 32-bit alignment, it is not worth using.

You can read this [VFPU memcpy](https://github.com/DaedalusX64/daedalus/blob/master/Source/SysPSP/Utility/FastMemcpyPSP.cpp) code here.

## Precision

The PSP has hardware support for single precision floats via Allegrex's FPU and the VFPU. However, it does not support double-precision maths. Double-precision arithmetic has to be performed in software and can be an enormous silent tax.

This is particularly important when porting code from other platforms. Operations that were inexpensive on other platforms can become a major bottleneck on PSP. Be aware of implicit promotion to double precision where this can sneak in:

```
float a = sin(x);
float b = x * 0.123;

// Prefer single precision where appropriate:
float a = sinf(x);
float b = x * 0.123f;
```

A real world example of this from Star Fox 64; Andross's brain drew 30 tentacles, each comprised of 10 segments, and calculates a sine wave for each segment's rotation. This is just 300 sine calculations per routine, but despite an optimised VFPU maths library and GU renderer, this scene's performance tanked. 

The cause was libultra's sine implementation - `sinf()` accepts and returns a float but it is evaluated as doubles. The full 300 calculations wasted 6.63ms of CPU time. Replacing this with a hardware-accelerated sine approximation improved framerate from 31.7FPS to 38.7FPS. Performance increased 22% just by changing the precision of one operation. This makes mathematical accuracy an extremely insidious source of performance debt when porting code from other platforms as it is often invisible. Use hardware-accelerated singles whenever appropriate.

This is an important lesson; before you try elaborate optimisations, first make sure your code is not emulating maths it doesn't have to!

### Preventing Double Precision

I recommend you add `-Wdouble-promotion` and `-Wfloat-conversion` to your Makefile flags to safeguard against doubles. Something as innocuous as multiplying by `2.0` instead of `2.0f` can force the PSP to take a slow software path. Modern programmers are often not used to processors that lack hardware double precision, so this is important. Note also that these flags will catch most but not all cases of doubles, and some doubles may be necessary, so consider it useful but not a solution. (Thanks to hrydgard for this tip!)

For trigonometry, you should use the VFPU's native `vsin`, `vcos`, `vrot` and `vasin` instructions where you can. The VFPU considers a full rotation to be 4.0, rather than 2π radians or 360 degrees, so convert your inputs and inverse-trigonometric outputs accordingly.

## APIs

PSPGL is a good choice when porting software to the PSP. It is a quite compact implementation of OpenGL ES 1.1 that sends commands straight to GE. In frontend-heavy programs, expect a penalty compared to GU of ~10% or more, but this is not scientific and heavily variable. A good PSPGL backend is better than a naive GU one.
Start with PSPGL if your ported software already has an OpenGL renderer, then rework it to GU if you are not satisfied with performance. Use more direct GE calls only if the bottleneck specifically demands it - measure it first.

SDL2 and SDL3 are similarly useful for covering the bases of porting software to PSP. PSP's implementations of SDL are mature and regularly maintained. Don't shy away from them; they will be more than adequate for most use cases.

## CPU Caches

The PSP's CPU has just 16KB instruction cache and 16KB data cache. When dealing with complex software, cache locality is likely to have a huge impact on performance! The compiler can only do so much to put the hottest code in the right place. One example from sf64-psp; converting Peppy's limbs to native PSP seemed to save 0.7ms on the title screen, from 15.5ms to 14.8ms. Removing the selector not only erased the optimisation but made the whole frame worse, down to 16.0ms. You should expect cache nightmares with such little space.

This does make the lowest level of optimisation difficult. Changing, moving, expanding or shrinking unrelated work can and will affect the performance of critical code, often making it difficult to tell if you are optimising anything at all. Without manual cache management, this leaves performance completely up to arrangement luck.

There are few good resources on dealing with this problem at present. The most recent research and testing comes from [GBAdhoc](https://gbadhoc.rayquaza.ca/docs/layout-pinning/), which profiled the hottest functions and pinned them to cache, improving performance by 7-25%. 

Related to this cache sensitivity, don't assume that `-O3` or `-Os` are the fastest flags for compiling. 

## Textures

Choosing the right texture format can be a significant factor in performance. The PSP is not especially fast at moving data around; optimising the format can avoid a lot of stalls. CLUT4 and CLUT8 are useful for reducing the footprint of textures. Keep them small and lower bit depth where possible! Format switching for textures is basically free. Combine this with native vertex formats, ideally not converted at runtime.

Swizzle your textures. **Always**. There's no reason not to - it significantly improves the speed at which the PSP can move and operate on them for free. The PSP can read textures from main memory fast, so don't try and stuff the already small VRAM with textures. Find a good sized texture cache - you'll probably need to experiment for the right number - and allow the code to decide. 

## Remove Work, Don't Bookkeep

The PSP does not like indexed work. Indexed geometry is slower on PSP than non-indexed geometry, even though traditionally this is a speedup. From Star Fox 64; a transformed water reuse experiment was performed where the game tried to avoid re-transforming water redundantly by using a large transformed representation. This made VFPU instructions fall by 39%, but performance regressed substantially (4.6ms). Subsequently, a rebatch that removed redundant loads won back 1.20ms per task. This is a textbook example of how trying to be too smart and bookkeeping / indexing your work typically runs worse than just crunching it.

## High Performance GE Design

Hrydgard documented a technique used by commercial developers who wanted to maximise the PSP's GPU capabilities that he calls the "double buffer command list" approach. The idea is simple; while the GE draws, the Allegrex is already preparing the next frame. An SDK example of this technique can be [found here](https://github.com/pspdev/pspsdk/blob/master/src/samples/gu/doublelist/doublelist.c). You will lose 1 frame of latency this way, due to the structure of this approach, but it enables more concurrent operation between CPU and GPU and thus better performance in CPU-intensive games.

He also warns against triangle strips, save for heavy geometry, as smaller strips are penalised on PSP. If you're writing raw display lists, you can just write PRIM commands sequentially without re-specifying the vertex buffer pointer and it will auto-increment, which is a useful trick. His "Tips for developing for the PSP" document is the source of that particular trick and elaborates on it slightly - it can be used for indexed draws too but as discussed earlier indexed work should be treated sceptically. In his words; "Avoid index buffers, use sequences of strips, use [MeshOptimizer](https://github.com/zeux/meshoptimizer) to split your meshes into strips optimally."

### The Case for 222MHz

Test at 222MHz. Yes, really. Few PSP developers nowadays target 222MHz because more speed is available to them, but 333MHz conceals pain points that become much easier to diagnose at the standard 222MHz. Not only does this encourage better systems engineering but you will find silent performance taxes that will make your 333MHz gameplay a lot smoother. If your game runs well at 222MHz, you have mastered the PSP.

In developing Star Fox 64, I found 222MHz to be invaluable in finding real pain points that were cloaked as generic CPU load. Actor and object frontend time on Allegrex spiked, bringing performance down from 60 to 40FPS, even when little else happened on-screen. This was being hidden as CPU load at 333MHz, but at 222MHz, I found that memory pressure was a bottleneck - and in synthetic tests I found that the penalty for memory contention was 2.25x worse at 222MHz, which penalised the CPU. This was a real silent problem at 333MHz! It was easy to find this at 222MHz because the GPU and memory bus scale with CPU speed, so they both dropped to 111MHz. This encouraged me to find memory solutions that I would have otherwise not have investigated.

This made me reopen scratchpad, and by filling it with hot functions, I saved up to 2.59ms of CPU time at 222MHz. It made me investigate the ME's local eDRAM, which I had left on the table almost entirely up to that point. The point is this; 222MHz testing made me come up with new, better solutions for the whole system.

## Debugging

Use the full set of debugging tools available to you. [PSPDEV](https://pspdev.github.io/debugging.html) has resources on PSPLink, gprof and GDB. PPSSPP's GE debugger is also very useful for finding graphical issues.

PSPLink is the obvious pick for real-time testing; you can set `profmode t` for hardware counters too. `psp-gprof` is very useful for finding hot functions and attacking them. Ensure you use it right! Regular `gprof` can get symbols muddled.

# References

The following links are useful further reading for exploring optimisation for the PSP. I have adapted some of their learnings here, and credit is due to them.

- PPSSPP: [Optimizing code for the GE](https://www.ppsspp.org/docs/development/psp-internals/ge-performance/)
- PPSSPP: [Tips for developing for the PSP](https://www.ppsspp.org/docs/development/psp-internals/psp-development/)
- Rodrigo Copetti: [PSP Architecture](https://www.copetti.org/writings/consoles/playstation-portable/)
- TyRaNiD: [The Naked PSP](https://uofw.github.io/upspd/docs/software/naked_psp.pdf)
- Jeremy Fitzhardinge: [PSP Cache HOWTO](https://uofw.github.io/upspd/docs/hardware/PSP_cache-howto.html)
- PSPSDK: [Topics](https://pspdev.github.io/pspsdk/topics.html) 