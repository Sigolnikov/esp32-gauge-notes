# The SD slot worked with FAT32 but failed with exFAT

My 64 GB exFAT card failed to mount. FatFs returned FR_NO_FILESYSTEM (13), which didn't tell me whether the problem was the card format or the connection.

I tried a known-good FAT32 card in the same slot. It mounted. The Arduino-ESP32 3.3.11 build I was using had exFAT disabled.

Trying a second card let me check the format without changing the wiring or erasing the original card.

I used OpenAI Codex to help write this up.
