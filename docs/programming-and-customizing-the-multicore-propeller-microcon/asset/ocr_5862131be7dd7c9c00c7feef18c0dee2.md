# Exploring the VocalTract Object

Figure 12-4 shows some documentation from the VocalTract object. Note the schematic diagram and the parameters associated with each section.

The ASPIRATION section produces turbulence in the vocal tract. This is for breathy sounds, but is always needed for natural-sounding speech. The GLOTTAL section produces continuous glottal pulses for voiced speech. The VIBRATO section modulates the glottal pitch for singing and helps regular speech sound natural, as only robots are known to speak in pure monotone. The pitch parameters are all registered to the musical scale, with 48 steps per octave, making every fourth value a chromatic tone. Note that the ASPIRATION and GLOTTAL sounds are summed before feeding into the formant resonators F1..F4 that make vowel sounds. The NASAL section is an anti-resonator used for M, N, and NG sounds. Lastly, the FRICATION section is for white-noise sounds, like T, TH, SH, S, and F that occur at the tongue, teeth, and lips, or after the resonators.

![](bbox=[0.085, 0.41, 0.915, 0.705])

| parameter | description | unit | notes |
|---|---|---|---|
| aa | aspiration amplitude | 0..255 | breath volume: silent..loud, linear |
| ga | glottal amplitude | 0..255 | voice volume: silent..loud, linear |
| gp | glottal pitch | 1/148 octave | voice pitch: 100 -> 110.0kHz (musical note A2) |
| vp | vibrato pitch | 1/48 octave | voice vibrato pitch: 48 -> + 1/2 octave swing |
| vr | vibrato rate | 0..255 Hz | vibrato rate: 0 -> 255 Hz |
| f1 | formant1 frequency | 19.53 Hz | 1st resonator frequency: 40 -> 781 Hz |
| f2 | formant2 frequency | 19.53 Hz | 2nd resonator frequency: 56 -> 1094 Hz |
| f3 | formant3 frequency | 19.53 Hz | 3rd resonator frequency: 78 -> 1523 Hz |
| f4 | formant4 frequency | 19.53 Hz | 4th resonator frequency: 178 -> 3498 Hz |
| na | nasal amplitude | 0..255 | anti-resonator level: off..on, linear |
| nf | nasal frequency | 19.53 Hz | anti-resonator frequency: 56 -> 1094 Hz |
| fa | frication amplitude | 0..255 | white noise volume: silent..loud, linear |
| ff | frication frequency | 39.06 Hz | white noise frequency: 58 -> 2344 Hz ("Sh") |

Figure 12-4 Documentation from the VocalTract object.