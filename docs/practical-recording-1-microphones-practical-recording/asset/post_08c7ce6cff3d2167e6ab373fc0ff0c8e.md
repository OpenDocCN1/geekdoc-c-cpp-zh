
oscillation and no overtones whatsoever. More complex waveforms can be produced by combining sine waves of different pitches and amplitudes, whereas a single sine wave has a rather dull sound lacking in character.

effect on the audio signal. They don't. These hi-fi tone controls are really just a basic equaliser. You can use them to make the low or high frequencies a little louder or softer, but they're incapable of removing these frequencies altogether.

Synthesisers are capable not only of reproducing these waveforms but also of reshaping them, sometimes radically. One of the most important reshaping devices is the filter, which removes overtones from the raw waveform, causing the sawtooth wave, for example, to sound progressively less bright the more the filter is used. In other words, the filter removes elements of the signal, which is why this type of synthesis is described as being subtractive.

The filters of a synthesiser have a rather more radical effect on the signal. When you turn up a low-pass filter, the sound becomes steadily duller until all you can hear is a rumble in the bass before the sound eventually disappears altogether, whereas, when you turn up a high-pass filter, the bass is steadily removed, the sound becoming more nasal until all that remains is a high-frequency hiss, which eventually disappears. The equaliser on your hi-fi can't do this.

![](img/6b59f69654272becace5a03e9e78e6a7_20_0.png)

A low-pass filter gradually removes overtones until only a sine wave remains

High- and low-pass filters normally offer a parameter that determines the point at which the filter begins to take effect (known as the corner, roll-off or cut-off frequency, or the 3dB down point), and this parameter is one of the most important in subtractive synthesis. Any frequencies that fall above this level (in the case of a low-pass filter) or below it (with a high-pass filter) are progressively attenuated.

Another very important parameter is filter resonance. This parameter has the effect of emphasising the frequencies around the corner frequency. The higher the resonance of the filter, the greater this area is emphasised until, when the resonance is turned all the way up, the filter begins to whistle. This is known as self-oscillation.

As the overtone content of the signal is reduced or removed altogether, the bright sound of the sawtooth wave gradually gives way to something duller. This involves a process known as low-pass filtering, whereby the high frequencies of a signal are attenuated (i.e. reduced in intensity) while its low-frequency content passes undiminished. Of course, it's possible to get filters that do the exact opposite, and these high-pass filters attenuate the low frequencies and allow the high frequencies to pass unaffected, creating a thinner, more nasal sound. When both types of filter are combined, frequencies above and below a particular band are attenuated, while frequencies within the band are allowed to pass undiminished. This is known as band-pass filtering.

![](img/6b59f69654272becace5a03e9e78e6a7_20_1.png)

Synth control panel displaying controls for filter corner frequency and resonance, the two critical parameters in subtractive synthesis

By now you're probably looking at the treble and bass controls on your hi-fi and wondering whether the low- and high-pass filters of a synthesiser have a similar

The Resonance control can be used to emphasise particular overtones and also to create interesting, dynamic effects, such as filter sweeps, while it's also responsible for many of the sounds typically associated with synths. Taken together, the Filter and Resonance controls of a synth offer a simple yet highly effective means of shaping the sound, which is one of the reasons why subtractive synthesis is still such a popular means of tone shaping.

Most of a synth's other components and parameters play a subordinate role in subtractive synthesis. Many of them are concerned with modulation, which is a means of performing automatically what you'd otherwise have to do by hand – making the sound alternately louder and quieter, for example, as though you were moving the Volume knob. Envelopes and LFOs are typical modulation sources.

An envelope generator applies a one-off modulation pattern to the signal each time a key is pressed. It can be used to control the volume, determining the rate at which the sound grows louder when the key is first pressed and how quickly it dies away when the key is released. Meanwhile, a second envelope generator might be applying a different modulation pattern to the filter so that the timbre gradually becomes duller the longer the note is sustained.

![](img/6b59f69654272becace5a03e9e78e6a7_21_0.png)

Envelopes begin when the key is depressed and modulate one of several parameters automatically

An LFO (Low-Frequency Oscillator) creates a similar effect, except that, rather than being a one-off event, the modulation pattern it produces is cyclic, which means that it's a waveform like that produced by any other oscillator except that it operates at a considerably lower frequency. Typical applications for periodic LFO modulation are vibrato (pitch modulation), wah-wah effects (filter modulation) and tremolo (volume modulation).

## Additive Synthesis

As its name implies, additive synthesis is the opposite of subtractive synthesis. Whereas with subtractive synthesis you start off with an overtone-rich sound and then remove parts of the overtone content using a filter, additive synthesis involves taking a sine wave (which has no overtones) and then creating the overtone pattern you want by adding other sine waves to it.

Complex waveforms are made up of partials comprising the fundamental (i.e. the first partial) and the overtones (the upper partials), and each partial is equivalent to a sine wave. Since any given waveform can be broken down into its constituent sine waves, it follows that, in theory, any sound can be recreated by combining sine waves of the correct pitch and amplitude.

In practice, things are rather more complex. If you wanted to synthesise a truly complex sound, such as a sentence of human speech, simply through the addition of sine waves, you'd need hundreds, if not thousands of oscillators, each with a constantly changing frequency and amplitude. Obviously, a device of such complexity would no longer resemble a musical instrument.

![](img/6b59f69654272becace5a03e9e78e6a7_21_1.png)

A mixer for overtones. On an additive synthesiser, waveforms are created by setting the volume levels of each partial, allowing sounds to be shaped with great precision

For this reason, commercial additive synthesisers offer a simplified form of additive synthesis known as *harmonic additive synthesis*, which uses a limited number (usually between 32 and 128) of sinusoidal oscillators confined in pitch to the notes of the harmonic series – in other words, to frequencies that are integer multiples of the fundamental frequency. If the frequency of the fundamental is f, the other oscillators will give 2f (the first harmonic), 3f (the second harmonic), 4f (the third harmonic) and so on, while inharmonic overtones – i.e. those whose frequencies are non-integer multiples of the fundamental frequency – are excluded. Nonetheless, it's possible to achieve a very wide palette of tone colours simply by varying the volume of the various harmonic overtones individually.

Synths that operate on the basis of additive synthesis are generally more complex and less intuitive than those that work by subtractive synthesis, which is doubtless why they're less popular, and also why you only ever come across digital models; analogue models would be too expensive to produce. Having said that, a very simple electro-mechanical form of additive synthesis underlies the good old Hammond organ, on which a great variety of timbres can be created by mixing sine waves, using the drawbars.

## Wavetable Synthesis

Typically, subtractive synthesis employs a few simple waveforms whose overtone content is attenuated – often quite drastically, but always in much the same way – by a filter, since a low-pass filter can only ever attenuate high frequencies, just as a high-pass filter can only ever attenuate low frequencies. Wavetable synthesis operates on much the same principle except that, instead of simple waveforms, the oscillators generate what are called *wavetables*.

A wavetable comprises several different waveforms which, like the individual frames of a cartoon, represent the successive forms of a developing sound. These waveforms are arranged in a meaningful order to recreate realistically the various stages (attack, release, etc) through which the sound of a regular instrument passes. The 'frames' can be played either individually or in sequence. Depending on the wavetable selected and its constituent waveforms, it's possible to produce sound patterns using wavetable synthesis that would be impossible to achieve using a filter.

![](img/6b59f69654272becace5a03e9e78e6a7_22_0.png)

In a wavetable, different waveforms are arranged in sequence

Wavetable synthesisers can produce very vibrant digital sounds that are a useful complement to the sound palette of a normal subtractive synth. Of course, if you dispense with the idea of using multiple waveforms and rely on using just the filter to shape the sound, your wavetable synth can produce typical subtractive analogue sounds.

Wavetable synthesis was invented by the German engineer Wolfgang Palm, whose firm, PPG, produced wavetable synths in the '70s and '80s and marketed them worldwide. Today, wavetable synths – including a software version of the PPG bestseller Wave 2.2/3 – are primarily associated with the German manufacturer Waldorf.

![](img/6b59f69654272becace5a03e9e78e6a7_22_1.png)

The Waldorf PPG 2.V is a software version of the classic PPG wavetable synthesiser
