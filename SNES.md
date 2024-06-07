# How do we hook into the emulator's main loop?
Intercept calls to [retro_run](https://github.com/snes9xgit/snes9x/blob/be53955553f973ad2d812e15f885d734eeb27936/libretro/libretro.cpp#L1818)


# How fast (Hz) does the main loop typically run?
60.6 Hz (on Tony's Macbook Air M2 2022)

# What does it cost to create a savestate?
[TODO](https://github.com/orgs/Playable-Quotes/projects/1/views/1?pane=issue&itemId=66612469): Measure the actual time spend saving the state (now that we know it is small enough not to disrupt the main loop much).

# How do we replay user-input events over time?
[TODO](https://github.com/orgs/Playable-Quotes/projects/1/views/1?pane=issue&itemId=66613186)
_We should respect sub-tick time granularity if needed on that platform._

# How do we get a pointer to the emulated system's main memory buffer and determine the size of the buffer?
We can call [retro_get_memory_data](https://github.com/snes9xgit/snes9x/blob/be53955553f973ad2d812e15f885d734eeb27936/libretro/libretro.cpp#L1868)"to get a pointer to the base and `retro_get_memory_size` to find the length.

# For memory-like mass storage, how do we find out which blocks have been accessed since the last tick?
#### Can we just use Frida's MemoryAccessMonitor?
 - Seems like MemoryAccessMonitor isn't fully implemented. There are mixed results with using it on windows, but with mixed results, so avoid it instead. 

# For the various mass storage systems, how much state changes between ticks on average?

