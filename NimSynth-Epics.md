# Application Re-architecture

**Summary:** Split the current application into `libns` core library, `nimsynth` SDL2 client, and independently compiled / dynamically loaded machine modules.

### libns

This library will contain all of the audio processing and patch modeling