# Why a boost gauge can stop climbing

My gauge hit a ceiling even though the display could draw higher numbers. The standard OBD-II intake pressure reading (PID 0x0B) fits in a single byte. It can only describe 0 to 255 kPa of absolute pressure.

For example, at 101 kPa ambient pressure the largest boost value that reading can represent is 255 − 101 = 154 kPa, or about 22 psi. Changing the dial scale can't recover a bigger number.

I kept that reading as a fallback and used a higher-range source when the controller supported one.


