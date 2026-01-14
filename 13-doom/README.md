# Fixes for PureDOOM lab

Two patches are included which fix the corrupted texture issue in the [13-doom lab in cs340lx-2025aut](https://github.com/dddrrreee/cs340lx-25aut/tree/main/labs/13-doom).

# Applying the patches

Apply 1072a45b.patch first, then ee1bcf0d.patch.

```
patch -p1 < 1072a45b.patch
patch -p1 < ee1bcf0d.patch
```

# Details

## 1072a45b.patch

### Main fix

The core of the text issue is in the `maptexture_t` structure:

```
typedef struct
{
    char name[8];
    bool masked; /*** <<< Bug is here ***/
    short width;
    short height;
    //void **columndirectory; // OBSOLETE
    int columndirectory; // [pd] If it's not used, at least make sure it's the right size! Pointers are 8 bytes in x64
    short patchcount;
    mappatch_t patches[1];
} maptexture_t;
```

This structure is serialized into the WAD file itself, so bytes will be read out and interpreted with this struct as an overlay.

The on-disk WAD layout expects `maptexture_t.masked` to be 32 bits; on ARM1176,
`bool` is 1 byte, so `width/height` are read from the wrong offsets and textures corrupt.
The patch forces `masked` to `int32_t` and adds `_Static_assert` checks for the field size
and the `width` offset (`__builtin_offsetof(maptexture_t, width) == 12`) to lock the ABI.

This fixes _most_ of the texture. A few narrow textures still glitch, which tends to come
from other type-punning/aliasing assumptions in the code (reading raw bytes through
struct pointers). Adding `-fno-strict-aliasing` tells the compiler not to "optimize through"
those casts.

In the same block I also pin signed overflow (`-fwrapv`) and `char` signedness
(`-fsigned-char`) so the fixed-point math and byte-stream parsing behave the way DOOM
expects.


## ee1bcf0d.patch

This follow-up patch applies the same lessons to a few other parts of the code.

### Exact width types

`ticcmd_t` is also a serialized structure, implemented used ambiguous types. These are changed to exact types. Defensive programming is good practice.
In some industries, there are major standard that would instantly classify this as a condition failure (by statute, not funcion), like AUTOSAR or MISRA.

I believe this fix helps with a lot of the movement "desync" in the demo playback.
(Notably, even in the SDL example that PureDOOM ships in their repo, the demo itself still desyncs! But not anywhere nearly as bad as on the Pi)

### Static asserts

Compile-time static asserts are added as an example of how to check requirements at compile time.

### `get_time_64_us`

The `get_time_64_us` function appears to be susceptible to "tearing" when reading from the timer.
The system timer is split across `clock_hi`/`clock_lo`; if `clock_lo` rolls over between
reads, combining a stale high with a new low can tear and jump time. The fix reads
hi/lo/hi and retries until the high word is stable before composing the 64-bit value.

### Tick handling in `G_ReadDemoTiccmd`

This is another bytestream deserialize. The original code relied on implementation-defined
behavior when converting the high byte to a signed `short`, and on right-shifting a
potentially negative `angleturn` when writing. The patch uses explicit `int8_t/uint8_t`
intermediates, unsigned shifts, and checks `demoend` before writing to avoid overruns.

### `I_GetTime` ??

`I_GetTime` now initializes its base time with an explicit flag and computes fractional
ticks as `(usec * TICRATE) / 1000000`. This avoids an ambiguous `basetime == 0` sentinel
and removes redundant integer divisions.

### Fixed-point math (`FixedMul` / `FixedDiv2`)

These routines are meant to be pure 16.16 fixed-point math. `FixedMul` now uses an explicit
64-bit integer intermediate (`__INT64_TYPE__`) instead of relying on whatever width
`long long` happens to be. `FixedDiv2` defaults to a 64-bit integer path with saturation on
divide-by-zero; the old `double` path is still available behind `FIXEDDIV2_USE_DOUBLE` as a
reference.

On ARM1176 there is no hardware divide, so both integer and floating divides are software.
The integer path is still the most faithful to the fixed-point spec and avoids
platform-specific floating rounding. The implementation also avoids UB (e.g., shifting
negative signed values) by casting through unsigned and using well-defined intermediates.
TODO: benchmark both paths on this target.
