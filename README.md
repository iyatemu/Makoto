# Makoto

Makoto is a standard for Yamaha YM2608-based sound cartridges designed for use with MSX computers.
Being a cartridge designed for use with MSX, the design aims for as near to universal compatibility across all MSX models as is practically achievable:
- MSX
- MSX2
- MSX2+
- MSX Turbo-R

As well as upcoming/in-development extensions to the MSX standard:
- MSX+
- MSX2++
- MSX Turbo R+
- MSX3
- etc.

This repository will serve as a base definition for features, and best practices for creating Makoto-compatible cartridges for MSX, as well as a guide on features that are mandatory or may be optionally added or removed.

# Mandatory for basic compatibility:
- I/O addressing at ports #14-17h.
- YM2608 and associated support circuitry (DAC, unity gain op-amp buffers at output).
- Amplified stereo output.
- 256kyte/2mbit sample DRAM.
- Selectable SSG/FM mixing ratios, minimum two, at 25% ("98-compatible") and 50% ("88-compatible")
- FM output matching Yamaha's SFG and SFK FM Sound Synthesizer units. As both expansions are Yamaha 4-operator synthesis similar patches may be used on both chips. Matching mixing levels will allow seamless use of both or either cartridge with each other or the internal SSG.

 # Options that will affect compatibility with other Makoto-compatible products.
- Additional addressing at 10h–13h to use the YM2608 internal SSG as a secondary MSX SSG
- SSG I/O breakout (free external access to SSG I/O pins for hobby/extension use)
- SSG I/O-controlled mixer
- SSG I/O PCM (use of SSG I/O busses with resistor ladders as crude raw PCM channels)
- Expanded ADPCM RAM (use of  SSG I/O to access additional banks of ADPCM sample memory)
- ADPCM input/recording.

# Options that will affect compatibility with MSX computers:
- Separate analog power supply derived from MSX bus 12v pins (removes compatibility with many Casio MSX1 models)
- Mixed mono cartridge output (if implemented, many MSX1 computers may not mix the output properly, or may not connect the external audio pin).

# Options that will not affect compatibility with MSX computers:
- An additional "full" SSG mixing level, that matches maximum SSG output to maximum FM output. This will allow for 2x PSG use at an acceptable level.
- Infinitely adjustable mixing for SSG (if used, there will be no default position to set SSG/FM mix for software or music that expects a specific level).
- Infinitely adjustable amplified output (volume control).
- Additional Non-amplified line output (simple line-level out, for use with external mixers).
- Internal mixer for MSX audio (phono jack to allow input from other sound cartridges or the total MSX output itself [with other potential audio expansions]).
